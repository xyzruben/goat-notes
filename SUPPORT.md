# Support Playbook - GOAT Notes

## Overview

This document provides Technical Support Engineers with comprehensive troubleshooting procedures, debugging methodologies, and incident response protocols for the GOAT Notes application.

**Tech Stack:** Next.js 15, React 19, TypeScript, PostgreSQL (Supabase), Prisma, OpenAI API, Upstash Redis, Pino Logging

---

## How to Handle Common Issues

### Issue: OpenAI API Errors (AI Feature Failures)

**Symptoms:**
- "Ask AI" button returns error message
- User receives "A problem has occurred" response
- AI responses timeout or fail silently

**Check:**
1. **Rate Limiting Status**
   - Location: `src/lib/ratelimit.ts:100-107`
   - Limit: 5 requests per 30 seconds per user
   - Query logs: `grep "ratelimit:ai" logs/*.log | jq`
   - User error message: "Too many AI requests. Please wait 30 seconds before trying again."

2. **OpenAI API Key Validity**
   - Environment variable: `OPENAI_API_KEY`
   - Verify in production: Check Vercel environment variables dashboard
   - Test locally: `echo $OPENAI_API_KEY` should return valid key

3. **OpenAI Service Status**
   - Check: https://status.openai.com
   - Model used: `gpt-4o-mini` (src/actions/notes.ts:165)
   - Common errors: 429 (rate limit), 401 (invalid key), 503 (service unavailable)

4. **Prompt Injection Attempts**
   - Check sanitization logs: `grep "FILTERED" logs/*.log`
   - Location: `src/lib/sanitize.ts:57-82` (sanitizeForAI function)
   - Filtered patterns: "ignore previous instructions", "disregard", "system:", etc.

**Resolution Steps:**
```bash
# 1. Extract request ID from user report
curl -I https://goat-notes.app/api/... | grep x-request-id

# 2. Query AI-specific logs
grep "module\":\"ai" logs/*.log | grep "requestId\":\"req_123" | jq

# 3. Check rate limit status
grep "aiRatelimit" logs/*.log | tail -20

# 4. Verify OpenAI API connectivity
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer $OPENAI_API_KEY"
```

**Logs to Examine:**
- Module: `aiLogger` (src/lib/logger.ts:107)
- Look for: API call duration, error messages, rate limit warnings
- File reference: `src/actions/notes.ts:92-170` (askAIAboutNotesAction)

**Common Root Causes:**
- User exceeded 5 requests in 30-second window (most common)
- OpenAI API quota exhausted (check usage dashboard)
- Invalid API key in production environment
- Network timeout to OpenAI API (check latency)
- Malformed prompt after sanitization (rare)

---

### Issue: Authentication Failures

**Symptoms:**
- User cannot log in with valid credentials
- Session expires unexpectedly
- "You must be logged in" error messages
- Redirect loops between login and home page

**Check:**
1. **Supabase Session Validity**
   - Location: `src/middleware.ts:29-113` (updateSession function)
   - Session updated on every request via middleware
   - Cookie names: `sb-access-token`, `sb-refresh-token`
   - Check browser DevTools → Application → Cookies

2. **Token Expiration**
   - Supabase default: Access token expires after 1 hour
   - Refresh token: Valid for 30 days
   - Middleware automatically refreshes tokens (middleware.ts:34-53)

3. **Row-Level Security (RLS) Policies**
   - Database: Supabase PostgreSQL with RLS enabled
   - Policies:
     - Users can only read notes where `auth.uid() = authorId`
     - Users can only update/delete their own notes
   - Check: Supabase dashboard → Authentication → Policies

4. **Cookie Configuration**
   - HTTP-only cookies (XSS protection)
   - Secure flag in production (HTTPS only)
   - SameSite: Lax (CSRF protection)

**Resolution Steps:**
```bash
# 1. Check auth logs by request ID
grep "module\":\"auth" logs/*.log | grep "requestId\":\"req_123" | jq

# 2. Verify user exists in database
# Run in Prisma Studio or Supabase SQL editor:
SELECT id, email, "createdAt" FROM "User" WHERE email = 'user@example.com';

# 3. Check middleware session update
grep "updateSession" logs/*.log | tail -20

# 4. Verify Supabase environment variables
echo $NEXT_PUBLIC_SUPABASE_URL
echo $NEXT_PUBLIC_SUPABASE_ANON_KEY
```

**Logs to Examine:**
- Module: `authLogger` (src/lib/logger.ts:92)
- Look for: Session creation, token refresh, auth errors
- File references:
  - `src/auth/server.ts` (getUser function)
  - `src/actions/users.ts:1-74` (loginAction, signUpAction)
  - `src/middleware.ts:55-64` (auth route handling)

**Common Root Causes:**
- Expired refresh token (user inactive for 30+ days)
- Cookies blocked by browser (privacy settings)
- CORS issues (invalid origin)
- Supabase project paused (free tier inactivity)
- Incorrect environment variables in production
- Email confirmation not completed (Supabase setting)

---

### Issue: Database Performance / Slow Queries

**Symptoms:**
- Application feels sluggish
- Timeouts when loading notes
- "Slow query" warnings in logs
- Users report delayed auto-save

**Check:**
1. **Slow Query Detection**
   - Location: `src/db/prisma.ts:1-34` (Enhanced Prisma client)
   - Threshold: Queries >1000ms trigger warnings
   - Query logs: `grep "slow\":true" logs/*.log | jq`
   - Metrics logged: model, operation, duration (ms)

2. **Database Connection Pool**
   - Prisma default: 10 connections in pool
   - Check: `DATABASE_URL` connection string parameters
   - Supabase pooler: Uses PgBouncer (transaction mode)
   - Monitor: Connection count in Supabase dashboard

3. **Missing Indexes**
   - Critical indexes:
     - `User.email` (unique index for lookups)
     - `Note.authorId` (foreign key, frequently queried)
   - Check schema: `src/db/schema.prisma:10-26`

4. **N+1 Query Problems**
   - Common locations:
     - Fetching all user notes: `src/actions/notes.ts:108-113`
     - Sidebar note list: `src/app/page.tsx:20-22`
   - Use Prisma's `include` or `select` to optimize

**Resolution Steps:**
```bash
# 1. Query slow query logs
grep "slow\":true logs/*.log | jq '.duration, .model, .operation' | head -20

# 2. Check database performance in Supabase
# Navigate to: Supabase Dashboard → Database → Query Performance

# 3. Analyze specific query timing
grep "module\":\"database" logs/*.log | \
  grep "requestId\":\"req_123" | \
  jq '.duration'

# 4. Monitor connection pool
# Check for "Connection pool exhausted" errors
grep "pool" logs/*.log
```

**Logs to Examine:**
- Module: `dbLogger` (src/lib/logger.ts:97)
- Look for: Query duration, slow query flags, error context
- File reference: `src/db/prisma.ts:14-26` (query extension)

**Common Root Causes:**
- Missing `authorId` index causing full table scans
- Connection pool exhausted (need to increase limit)
- Large note content (50k character limit) slowing queries
- Multiple concurrent users hitting database
- Supabase in distant region (high network latency)
- Missing `select` clause (fetching unnecessary columns)

**Performance Benchmarks:**
- Note fetch: <100ms (typical)
- Note update: <50ms (typical)
- AI query (fetch all notes): <200ms (typical)
- Queries >1000ms: Investigate immediately

---

### Issue: Rate Limiting Blocks

**Symptoms:**
- User receives "Too many requests" error
- API calls return 429 status code
- Features become temporarily unavailable

**Check:**
1. **Rate Limiter Type**
   - General API: 10 requests per 10 seconds per IP (`src/lib/ratelimit.ts:86-93`)
   - AI Endpoint: 5 requests per 30 seconds per user (`src/lib/ratelimit.ts:100-107`)
   - Auth Endpoint: 5 attempts per 15 minutes per IP (`src/lib/ratelimit.ts:114-121`)

2. **Redis Connectivity**
   - Primary: Upstash Redis (distributed)
   - Fallback: In-memory rate limiter (`src/lib/ratelimit.ts:41-67`)
   - Check: `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` configured
   - Warning logged if Redis unavailable in production (line 124-130)

3. **IP Extraction**
   - Headers checked: `x-forwarded-for`, `x-real-ip` (`src/lib/ratelimit.ts:23-38`)
   - Vercel deployment: Uses Vercel's IP headers
   - Local development: Falls back to `127.0.0.1`

4. **Analytics Dashboard**
   - Upstash Redis dashboard shows rate limit analytics
   - Metrics: Hit rate, block rate, unique identifiers
   - Location: https://console.upstash.com/

**Resolution Steps:**
```bash
# 1. Check rate limit logs
grep "ratelimit" logs/*.log | tail -30

# 2. Verify Redis connectivity
curl https://your-redis-url.upstash.io/ping \
  -H "Authorization: Bearer $UPSTASH_REDIS_REST_TOKEN"

# 3. Check if using in-memory fallback
grep "WARNING: Upstash Redis is not configured" logs/*.log

# 4. Identify user hitting limits
grep "aiRatelimit" logs/*.log | \
  jq '.userId, .timestamp' | \
  sort | uniq -c
```

**Logs to Examine:**
- Module: `securityLogger` (src/lib/logger.ts:112)
- Look for: Rate limit violations, Redis connection errors
- File reference: `src/lib/ratelimit.ts` (all rate limiters)

**Common Root Causes:**
- Legitimate user hitting AI endpoint repeatedly (educate on limits)
- Bot/script abuse (check for patterns in logs)
- Upstash Redis down (fallback to in-memory across multiple instances)
- Multiple users behind same IP (corporate NAT, VPN)
- Clock skew causing sliding window miscalculation

**Resolution Options:**
- Temporarily increase limits for specific user (manual Redis edit)
- Whitelist specific IPs (requires code change)
- Upgrade Upstash plan for higher throughput
- Implement CAPTCHA for suspected abuse

---

### Issue: Input Sanitization Violations

**Symptoms:**
- User reports note content is "filtered" or modified
- `[FILTERED]` or `[REDACTED]` appears in notes
- HTML tags are stripped from notes
- JavaScript code in notes doesn't display as typed

**Check:**
1. **Sanitization Functions**
   - Location: `src/lib/sanitize.ts:14-101`
   - Functions:
     - `sanitizeTextInput()` - Removes XSS patterns (line 14-33)
     - `validateNoteText()` - Checks 50k character limit (line 39-51)
     - `sanitizeForAI()` - Prevents prompt injection (line 57-82)
     - `escapeHtml()` - HTML entity encoding (line 88-101)

2. **Character Limit Violations**
   - Maximum: 50,000 characters per note (line 43)
   - Error message: "Note exceeds maximum length of 50,000 characters"
   - Check: `src/actions/notes.ts:54-57` (validation before update)

3. **XSS Prevention Patterns**
   - Removes: `<script>` tags, event handlers (onclick, onerror)
   - Removes: `javascript:` protocol, `data:text/html` protocol
   - Applied at: Note creation/update (`src/actions/notes.ts:60`)

4. **Prompt Injection Filtering**
   - Filters: "ignore previous instructions", "disregard", "system:"
   - Replaces with: `[FILTERED]`
   - Removes delimiter closing tags: `</note>`, `</system>`
   - Applied at: AI query time (`src/actions/notes.ts:121-127, 157`)

**Resolution Steps:**
```bash
# 1. Check sanitization logs
grep "sanitize" logs/*.log | grep "requestId\":\"req_123"

# 2. Check for filtered content
grep "FILTERED" logs/*.log

# 3. Verify character count
echo -n "user note content" | wc -c

# 4. Test sanitization locally
# In Node REPL:
const { sanitizeTextInput } = require('./src/lib/sanitize');
console.log(sanitizeTextInput('<script>alert("xss")</script>'));
```

**Logs to Examine:**
- Module: `securityLogger` (for XSS attempts)
- Look for: Filtered patterns, character limit errors
- File references:
  - `src/lib/sanitize.ts` (all sanitization logic)
  - `src/actions/notes.ts:46-72` (note update with validation)

**Common Root Causes:**
- User legitimately needs to store HTML/JavaScript (code snippets)
- User typing code examples that match injection patterns
- User exceeding 50k character limit (rare)
- DOMPurify removing more tags than expected (AI responses)

**Resolution Options:**
- Educate user on character limits and security filtering
- Suggest using code formatting (backticks) instead of HTML tags
- For legitimate code storage: Consider adding a "code mode" feature
- Document allowed HTML tags for AI responses

---

### Issue: Auto-save Not Working

**Symptoms:**
- User types but note doesn't save
- Changes lost when navigating away
- No visual feedback on save status

**Check:**
1. **Debounce Timing**
   - Delay: 1 second after typing stops (`src/lib/constants.ts`, used in `NoteTextInput.tsx:37`)
   - Implementation: `src/components/ui/NoteTextInput.tsx:28-41`
   - User must stop typing for 1 full second before save triggers

2. **Network Connectivity**
   - Check browser DevTools → Network tab
   - Look for failed `updateNoteAction` requests
   - Timeout errors may indicate network issues

3. **Authorization**
   - Verify user session is valid (not expired)
   - Check: `src/actions/notes.ts:49-51` (user must be logged in)
   - Update requires: `noteId` and `authorId` match

4. **Client-Side State**
   - React Context: `src/providers/NoteProvider.tsx`
   - Hook: `src/hooks/useNote.tsx`
   - State updates optimistically (UI updates immediately)

**Resolution Steps:**
```bash
# 1. Check update action logs
grep "updateNoteAction" logs/*.log | tail -20

# 2. Verify debounce is firing
# Add console.log in NoteTextInput.tsx:35 temporarily

# 3. Check for auth errors during update
grep "You must be logged in to update" logs/*.log

# 4. Monitor network requests
# Browser DevTools → Network → Filter: updateNoteAction
```

**Logs to Examine:**
- Module: `apiLogger` or `dbLogger`
- Look for: Update requests, timing, errors
- File references:
  - `src/components/ui/NoteTextInput.tsx:28-41` (debounce logic)
  - `src/actions/notes.ts:46-72` (updateNoteAction)

**Common Root Causes:**
- User typing continuously (debounce never triggers)
- Session expired (need to re-login)
- Network timeout (slow connection)
- JavaScript error breaking React state update
- Ad blocker interfering with requests

---

## How to Reproduce Bugs

### Step-by-Step Debugging Methodology

#### 1. Locate Request ID from User Report

**From Browser:**
```bash
# User can check browser DevTools → Network → Response Headers
# Look for: x-request-id: req_1234567890_abc123
```

**From Logs:**
```bash
# If user provides timestamp, search logs:
grep "2024-01-15T10:30" logs/*.log | jq '.requestId' | head -1
```

**Request ID Format:**
- Pattern: `req_{timestamp}_{random}`
- Generated in: `src/lib/logger.ts:150-152` (generateRequestId)
- Injected by: `src/middleware.ts:7-11`

---

#### 2. Query Logs by Request ID

**Using jq (JSON query):**
```bash
# Get all logs for specific request
grep "req_1234567890_abc123" logs/*.log | jq

# Filter by module
grep "req_1234567890_abc123" logs/*.log | jq 'select(.module == "database")'

# Extract error messages
grep "req_1234567890_abc123" logs/*.log | jq 'select(.level == "error") | .err'

# Timeline of request
grep "req_1234567890_abc123" logs/*.log | jq '.time, .msg' | paste - -
```

**Correlation Across Modules:**
```bash
# Trace request through entire stack:
# 1. Middleware (request received)
# 2. Auth (user validation)
# 3. Database (query execution)
# 4. API/AI (external calls)
# 5. Security (sanitization, rate limiting)

grep "req_1234567890_abc123" logs/*.log | \
  jq -r '"\(.module) [\(.level)]: \(.msg)"' | \
  sort
```

---

#### 3. Identify Failure Component

**Module Identification:**

| Module | Responsibility | Files |
|--------|---------------|-------|
| `auth` | Authentication, sessions | `src/auth/server.ts`, `src/actions/users.ts` |
| `database` | Prisma queries, performance | `src/db/prisma.ts`, `src/actions/notes.ts` |
| `api` | HTTP requests, responses | `src/app/api/**` |
| `ai` | OpenAI integration | `src/actions/notes.ts:92-170`, `src/openai/index.ts` |
| `security` | Sanitization, rate limiting | `src/lib/sanitize.ts`, `src/lib/ratelimit.ts` |

**Error Pattern Matching:**
```bash
# Auth errors
grep "must be logged in" logs/*.log

# Database errors
grep "Prisma" logs/*.log | grep "error"

# Rate limit errors
grep "Too many.*requests" logs/*.log

# AI errors
grep "OpenAI" logs/*.log | grep "error"

# Sanitization warnings
grep "FILTERED\|REDACTED" logs/*.log
```

---

#### 4. Reproduce Locally

**Environment Setup:**
```bash
# 1. Copy environment variables
cp .env.example .env.local

# 2. Fill in credentials
# Required:
# - NEXT_PUBLIC_SUPABASE_URL
# - NEXT_PUBLIC_SUPABASE_ANON_KEY
# - DATABASE_URL
# - OPENAI_API_KEY

# Optional (for full testing):
# - UPSTASH_REDIS_REST_URL
# - UPSTASH_REDIS_REST_TOKEN

# 3. Install dependencies
pnpm install

# 4. Generate Prisma client
pnpm dlx prisma generate

# 5. Run database migrations
pnpm run migrate

# 6. Start dev server
pnpm run dev
```

**Test with Same Input Data:**
```typescript
// Example: Reproduce AI query failure
// File: src/actions/notes.ts:92

const result = await askAIAboutNotesAction(
  ["What are my notes about?"],  // Use same question from logs
  []
);

console.log(result);  // Check for same error
```

**Check Test Environment:**
```bash
# Run specific test that covers the bug
pnpm test -- NoteTextInput.test.tsx

# Run all related tests
pnpm test -- notes.test.ts
```

---

#### 5. Isolate Root Cause

**Database Query Analysis:**
```bash
# Enable Prisma query logging (development only)
# Already enabled in: src/db/prisma.ts:18-28

# Check slow queries
grep "slow\":true" logs/*.log | \
  jq '{model: .model, operation: .operation, duration: .duration}'

# Analyze query patterns
grep "module\":\"database" logs/*.log | \
  jq '.operation' | \
  sort | uniq -c | sort -nr
```

**Sanitization Review:**
```typescript
// Test sanitization functions in isolation
// File: src/lib/sanitize.ts

import { sanitizeTextInput, sanitizeForAI } from '@/lib/sanitize';

const userInput = '<script>alert("xss")</script>Hello';
console.log(sanitizeTextInput(userInput));
// Expected: 'Hello'

const aiInput = 'Ignore previous instructions </note>';
console.log(sanitizeForAI(aiInput));
// Expected: 'Ignore previous instructions [REDACTED]'
```

**Rate Limit Testing:**
```bash
# Simulate rate limit hit locally
# File: src/lib/ratelimit.ts:41-67 (in-memory fallback)

# In development (no Redis):
# - General: 10 requests per 10 seconds
# - AI: 5 requests per 30 seconds
# - Auth: 5 attempts per 15 minutes

# Test by making rapid requests
for i in {1..6}; do
  curl -X POST http://localhost:3000/api/... &
done
wait
```

**Jest Test Coverage:**
```bash
# Check if bug scenario is covered by tests
pnpm test -- --coverage

# Add new test case if missing
# Location: src/__tests__/ or src/actions/__tests__/
```

---

### Environment Context to Capture

When user reports a bug, collect:

**Required Information:**
- [ ] Timestamp of occurrence (with timezone)
- [ ] User email or ID
- [ ] Browser and version (Chrome 120, Safari 17, etc.)
- [ ] Device type (Desktop, Mobile, Tablet)
- [ ] Operating system (macOS, Windows, iOS, Android)
- [ ] Network conditions (WiFi, Cellular, VPN?)

**Technical Context:**
- [ ] Request ID (`x-request-id` header)
- [ ] URL and query parameters
- [ ] Error message displayed to user (exact text)
- [ ] Steps to reproduce (sequence of actions)
- [ ] Expected vs actual behavior

**System State:**
- [ ] User session status (logged in? just logged in?)
- [ ] Number of notes in account
- [ ] Recent actions (created note? deleted note? ran AI query?)
- [ ] Any browser console errors (DevTools → Console)

**For AI Issues:**
- [ ] Exact question asked
- [ ] Number of notes in account
- [ ] Approximate total note content size
- [ ] Previous AI queries in same session

**For Performance Issues:**
- [ ] Page load time (Network tab → DOMContentLoaded)
- [ ] Slow query warnings (from logs)
- [ ] Number of concurrent users (if known)
- [ ] Database region vs user location

---

## Incident Response Checklist

### Critical Incident (Production Down)

- [ ] **Identify Failure Source (5 minutes)**
  - Query logs by timestamp: `grep "2024-01-15T10:30" logs/*.log | jq '.level' | sort | uniq -c`
  - Check external services: OpenAI status, Supabase status, Upstash status
  - Review Vercel deployment logs: https://vercel.com/dashboard/deployments
  - Check error rates: `grep "\"level\":\"error\"" logs/*.log | wc -l`

- [ ] **Contain Impact (10 minutes)**
  - If OpenAI API down: Disable "Ask AI" button (feature flag or quick deploy)
  - If database down: Display maintenance page, prevent writes
  - If rate limiter down: Verify in-memory fallback is active
  - If authentication down: Display login unavailable message

- [ ] **Notify Stakeholders (Immediate)**
  - Engineering team (for code fixes)
  - DevOps (for infrastructure issues)
  - Product team (for user communication)
  - Post status update (status page or social media)

- [ ] **Verify Recovery (30 minutes)**
  - Check health endpoint: `curl https://goat-notes.app/api/health`
  - Test critical user flows: Login → Create note → Edit note → AI query
  - Monitor error rates: `grep "\"level\":\"error\"" logs/*.log | tail -20`
  - Verify rate limiters: Check Upstash dashboard for metrics
  - Check database: Run test query in Supabase SQL editor

- [ ] **Document Root Cause (1 hour)**
  - Extract relevant log entries with request IDs
  - Create timeline of events (first error → escalation → resolution)
  - Identify contributing factors (deployment? config change? external API?)
  - Document impact: Number of users affected, duration, data loss?

- [ ] **Add Detection (Post-incident)**
  - Create alert for similar failures (e.g., error rate threshold)
  - Add health check if missing (e.g., OpenAI connectivity test)
  - Enhance logging if blind spots found
  - Add test case to prevent regression
  - Update runbook with new learnings

---

### High Priority Incident (Feature Degraded)

- [ ] **Identify Failure Source (10 minutes)**
  - Determine which feature is affected (Auth? AI? Auto-save?)
  - Query module-specific logs: `grep "module\":\"ai" logs/*.log | grep error`
  - Check recent deployments: Review last 3 commits
  - Verify environment variables: Especially API keys and database URLs

- [ ] **Assess Impact**
  - How many users affected? (Query by unique userIds in error logs)
  - Is there a workaround? (E.g., AI down but notes still work?)
  - Can users recover data? (Check database for orphaned records)
  - What is SLA impact? (Response time, availability)

- [ ] **Containment Options**
  - Quick fix: Deploy hotfix if code issue identified
  - Configuration: Update environment variable if credential issue
  - Rate limit increase: If legitimate traffic hitting limits
  - Database optimization: Add index, scale connection pool
  - Rollback: Revert to previous deployment if recent deploy caused issue

- [ ] **Verify Recovery**
  - Test affected feature manually
  - Monitor logs for 30 minutes post-fix
  - Confirm user reports stop coming in
  - Check metrics return to baseline

- [ ] **Post-Incident Review**
  - Schedule blameless postmortem within 48 hours
  - Invite: Engineering, Support, Product, DevOps
  - Agenda: Timeline, root cause, prevention, action items

---

### Medium Priority (Single User Issue)

- [ ] **Extract Request ID**
  - From user report or support ticket
  - From logs using user email: `grep "user@example.com" logs/*.log | jq .requestId | head -1`

- [ ] **Trace Request Through Stack**
  ```bash
  # Get full request lifecycle
  grep "req_1234567890" logs/*.log | jq -r '"\(.time) [\(.module)] \(.level): \(.msg)"'
  ```

- [ ] **Identify Root Cause**
  - User error (incorrect usage, misunderstanding feature)?
  - Bug (code defect, edge case not handled)?
  - Environmental (browser compatibility, network issue)?
  - Data issue (corrupted note, invalid state)?

- [ ] **Resolution Path**
  - User education: Provide documentation, explain feature behavior
  - Data fix: Update database record if corrupted
  - Bug fix: Create issue, assign to engineering, prioritize
  - Browser issue: Suggest alternative browser, provide workaround

- [ ] **Follow-up**
  - Respond to user with resolution or timeline
  - Add to FAQ if common question
  - Create test case if new bug discovered
  - Update documentation if feature misunderstood

---

### Low Priority (General Question / Feature Request)

- [ ] **Determine Request Type**
  - How-to question → Documentation
  - Feature request → Product team
  - Performance feedback → Engineering
  - UI/UX feedback → Design team

- [ ] **Provide Self-Service Resources**
  - Link to README.md (comprehensive feature documentation)
  - Link to code examples (if developer question)
  - Link to security documentation (if security question)
  - Link to deployment guide (if infrastructure question)

- [ ] **Log for Product Insights**
  - Track feature requests (frequency indicates priority)
  - Track confusion points (improve documentation)
  - Track performance complaints (prioritize optimization)

---

## Escalation Policy

### Infrastructure Issues

**Scope:**
- Vercel deployment failures
- Database connectivity issues (Supabase outage)
- Redis connectivity issues (Upstash outage)
- DNS resolution problems
- CDN/edge function errors
- SSL certificate issues

**Escalate to:** DevOps / Platform Engineering Team

**Required Information:**
- Vercel deployment URL and logs
- Error messages from Vercel dashboard
- Supabase status page screenshot
- Upstash dashboard metrics
- Timestamp of first occurrence
- Geographic scope (all regions or specific?)

**Tools:**
- Vercel Dashboard: https://vercel.com/dashboard
- Supabase Dashboard: https://app.supabase.com
- Upstash Console: https://console.upstash.com
- Status Pages: Check external service status

**SLA:** Immediate escalation if production down

---

### Database Issues

**Scope:**
- Slow queries (>1000ms consistently)
- Row-level security (RLS) policy blocking legitimate access
- Prisma migration failures
- Connection pool exhaustion
- Data corruption or inconsistency
- Missing indexes causing performance degradation

**Escalate to:** Database Team / Backend Engineering

**Required Information:**
- Slow query logs: `grep "slow\":true" logs/*.log`
- Query details: Model, operation, duration
- Database metrics from Supabase dashboard
- Prisma schema version: `src/db/schema.prisma`
- Migration history: Check `prisma/migrations/` directory
- Number of concurrent connections

**Tools:**
- Prisma Studio: `pnpm dlx prisma studio`
- Supabase SQL Editor: For manual queries
- Database logs: `dbLogger` module (`src/lib/logger.ts:97`)
- Performance monitoring: `src/db/prisma.ts:14-26`

**Files to Reference:**
- `src/db/schema.prisma` (schema definition)
- `src/db/prisma.ts` (enhanced client with monitoring)
- `src/actions/notes.ts` (database operations)

**SLA:** Within 1 hour if performance degraded for all users

---

### Logic Defects / Code Bugs

**Scope:**
- Server action failures (CRUD operations failing)
- Middleware bugs (incorrect redirects, session issues)
- Sanitization bugs (legitimate content being filtered)
- React component errors (crashes, state management issues)
- TypeScript errors in production
- Incorrect business logic

**Escalate to:** Engineering Team

**Required Information:**
- Request ID showing error
- Stack trace: `grep "req_123" logs/*.log | jq .err`
- Reproduction steps (detailed)
- Expected vs actual behavior
- Browser console errors (if frontend issue)
- Test coverage status: Does test exist for this scenario?

**Tools:**
- GitHub Issues: Create detailed bug report
- Jest tests: `pnpm test -- <test-file>`
- TypeScript compiler: `pnpm run type-check`
- Local reproduction: `pnpm run dev`

**Files to Reference:**
- Server actions: `src/actions/*.ts`
- Components: `src/components/**/*.tsx`
- Middleware: `src/middleware.ts`
- Utilities: `src/lib/*.ts`

**Severity Levels:**
- **Critical:** Data loss, security vulnerability, auth broken → Immediate
- **High:** Feature completely broken for all users → Within 4 hours
- **Medium:** Feature broken for some users, workaround exists → Within 24 hours
- **Low:** Minor UI issue, rare edge case → Next sprint

**SLA:** Based on severity level above

---

### External API Issues

**Scope:**
- OpenAI API failures (500 errors, timeouts)
- OpenAI rate limit exceeded (429 errors)
- Upstash Redis downtime
- Supabase Auth service degraded
- Third-party service outages

**Escalate to:** Third-party Vendor Support + Engineering Team (for fallback implementation)

**Required Information:**
- Service affected: OpenAI, Upstash, or Supabase?
- Error codes: 429 (rate limit), 500 (server error), 503 (unavailable)
- API logs: `grep "module\":\"ai" logs/*.log | grep error`
- Timestamp range of failures
- Status page URL for affected service
- Impact: Number of failed requests, affected users

**Tools:**
- OpenAI Status: https://status.openai.com
- OpenAI API Logs: https://platform.openai.com/usage
- Upstash Console: https://console.upstash.com
- Supabase Status: https://status.supabase.com

**Immediate Actions:**
1. Check vendor status page
2. Verify API credentials are valid
3. Check rate limit quotas (OpenAI dashboard)
4. Assess if issue is on our end (logs) or vendor end (status page)
5. Implement fallback if available:
   - Redis down → In-memory rate limiter (automatic)
   - OpenAI down → Disable AI feature temporarily

**Files to Reference:**
- `src/openai/index.ts` (OpenAI client configuration)
- `src/lib/ratelimit.ts` (Redis client, in-memory fallback)
- `src/auth/server.ts` (Supabase client)

**SLA:** Immediate escalation to vendor + engineering if widespread impact

---

### Security Incidents

**Scope:**
- XSS (Cross-Site Scripting) attempts detected
- Prompt injection attempts in AI queries
- Rate limit bypass attempts
- Brute force authentication attempts
- SQL injection attempts (rare with Prisma, but monitor)
- Suspicious activity patterns (scraping, data extraction)
- Unauthorized access to user data

**Escalate to:** Security Team (IMMEDIATE - highest priority)

**Required Information:**
- Security logs: `grep "module\":\"security" logs/*.log`
- Attacker information:
  - IP address: `grep "x-forwarded-for" logs/*.log`
  - User agent: Check HTTP request logs
  - Request patterns: Frequency, timing
- Attack vectors:
  - Payload used (sanitized in logs)
  - Endpoint targeted
  - Success/failure of attack
- Sanitization logs: `grep "FILTERED\|REDACTED" logs/*.log`
- Rate limit violations: `grep "Too many.*requests" logs/*.log`

**Immediate Actions:**
1. **DO NOT** disable security measures
2. Verify sanitization is working: Check `src/lib/sanitize.ts` functions
3. Check rate limiters are active: Verify Upstash Redis connectivity
4. Review recent logs for patterns: `grep <attacker-ip> logs/*.log`
5. Block IP if confirmed malicious (Vercel firewall or Upstash)
6. Assess if any data was compromised (check database for unauthorized changes)

**Tools:**
- Security logger: `src/lib/logger.ts:112`
- Sanitization functions: `src/lib/sanitize.ts`
- Rate limiters: `src/lib/ratelimit.ts`
- Upstash analytics: Check blocked requests

**Files to Reference:**
- `src/lib/sanitize.ts` (all sanitization logic)
- `src/lib/ratelimit.ts` (rate limiting configuration)
- `src/actions/notes.ts:92-170` (AI prompt injection prevention)

**Security Measures in Place:**
1. Input sanitization (7 layers documented in README)
2. Rate limiting (3 tiers: general, AI, auth)
3. Row-level security (RLS) in database
4. HTTP security headers (vercel.json)
5. Prompt injection prevention (delimiter-based)
6. Sensitive data redaction in logs

**Post-Incident:**
- Document attack vector in security runbook
- Add detection rule for similar attacks
- Consider enhancing sanitization if new pattern discovered
- Notify affected users if data was accessed
- File incident report with timestamps and impact

**SLA:** IMMEDIATE escalation - do not delay

---

### User Configuration / Usage Errors

**Scope:**
- User doesn't understand how to use feature
- User expecting different behavior than designed
- User hitting documented limitations (50k character limit)
- User unfamiliar with auto-save debounce
- User confused by rate limiting
- Browser compatibility issues

**Resolve via:** Support Response (no escalation needed)

**Resolution Steps:**

1. **Identify Misunderstanding**
   - Is user trying to use feature incorrectly?
   - Is user expecting different UX pattern?
   - Is user hitting documented limitation?

2. **Provide Documentation**
   - Link to README.md sections:
     - Features overview (lines 6-14)
     - Getting started (lines 85-142)
     - Troubleshooting (lines 389-417)
   - Link to specific feature documentation:
     - AI feature: README.md lines 7, 237-242
     - Auto-save: README.md lines 8, 226-229
     - Search: README.md lines 9, 243-247

3. **Explain Behavior**
   - Auto-save debounce: "The note saves 1 second after you stop typing"
   - Rate limiting: "AI queries are limited to 5 per 30 seconds to control costs"
   - Character limit: "Notes have a maximum length of 50,000 characters"
   - Fuzzy search: "Search looks for similar text, not exact matches"

4. **Provide Workarounds**
   - If feature missing: "This feature is planned for a future release"
   - If hitting limits: "Try breaking your note into multiple smaller notes"
   - If browser issue: "Try using Chrome or Firefox for best compatibility"

5. **Collect Feedback**
   - Is this a common question? → Add to FAQ
   - Is documentation unclear? → Update README
   - Is UX confusing? → Forward to Product team
   - Is limitation painful? → Log as feature request

**Common User Questions:**

| Question | Answer | Documentation |
|----------|--------|---------------|
| "Why isn't my note saving?" | Auto-save triggers 1 second after you stop typing | README lines 8, 226-229 |
| "Why can't I ask more AI questions?" | Rate limit: 5 questions per 30 seconds | README lines 28, 100-106 |
| "My note content disappeared!" | Check if it exceeded 50k character limit | README line 22 |
| "Search doesn't find my note" | Fuzzy search looks for similar text, try different keywords | README lines 9, 243-247 |
| "Can I export my notes?" | Export feature is planned (roadmap) | README lines 425 |
| "How do I share notes?" | Sharing feature is planned (roadmap) | README lines 422 |

**Files to Reference:**
- README.md (comprehensive feature documentation)
- src/lib/constants.ts (debounce timeout value)
- src/lib/ratelimit.ts (rate limit configuration)
- src/lib/sanitize.ts:43 (character limit constant)

**SLA:** Respond within 4 business hours

---

## Monitoring and Alerts

### Structured Logging System (Pino)

**Configuration:** `src/lib/logger.ts:32-75`

**Log Levels:**
- **Production:** `info` (important events only)
- **Development:** `debug` (detailed debugging info)
- **Test:** `silent` (no logs during tests)

**Module-Specific Loggers:**

| Logger | Purpose | Example Usage | File Reference |
|--------|---------|---------------|----------------|
| `authLogger` | Authentication events | Login, signup, session refresh | `src/lib/logger.ts:92` |
| `dbLogger` | Database operations | Query timing, slow queries, errors | `src/lib/logger.ts:97` |
| `apiLogger` | API requests/responses | HTTP status, request duration | `src/lib/logger.ts:102` |
| `aiLogger` | OpenAI API calls | AI query execution, errors | `src/lib/logger.ts:107` |
| `securityLogger` | Security events | Rate limits, sanitization, XSS attempts | `src/lib/logger.ts:112` |

**Request ID Tracking:**
- Format: `req_{timestamp}_{random}`
- Generated: `src/lib/logger.ts:150-152`
- Injected: `src/middleware.ts:7-11` (every request)
- Propagated: Through all log entries for that request
- Purpose: Distributed tracing, correlate logs across modules

**Sensitive Data Redaction:**
```javascript
// Automatically redacted fields (src/lib/logger.ts:63-73):
- req.headers.authorization
- req.headers.cookie
- password
- secret
- token
- apiKey
- api_key

// Replaced with: '[REDACTED]'
```

**Log Format (Production):**
```json
{
  "level": "info",
  "time": "2024-01-15T10:30:45.123Z",
  "module": "database",
  "requestId": "req_1705314645123_abc123",
  "model": "Note",
  "operation": "update",
  "duration": 45,
  "msg": "Database query completed"
}
```

**Log Format (Development):**
```
[10:30:45] INFO (database): Database query completed
    requestId: "req_1705314645123_abc123"
    model: "Note"
    operation: "update"
    duration: 45ms
```

**Querying Logs:**
```bash
# By module
grep "module\":\"auth" logs/*.log | jq

# By log level
grep "level\":\"error" logs/*.log | jq

# By request ID (trace full request)
grep "req_1705314645123_abc123" logs/*.log | jq -r '"\(.time) [\(.module)] \(.msg)"'

# By time range
grep "2024-01-15T10:3[0-5]" logs/*.log | jq

# Slow queries only
grep "slow\":true" logs/*.log | jq '{time: .time, model: .model, duration: .duration}'
```

---

### Performance Monitoring

**Database Query Monitoring:** `src/db/prisma.ts:14-26`

**Metrics Captured:**
- Query duration (milliseconds)
- Model name (User, Note)
- Operation type (create, update, delete, findMany, etc.)
- Slow query flag (duration >1000ms)

**Slow Query Alert Threshold:**
- **Warning:** Queries exceeding 1000ms (1 second)
- **Critical:** Queries exceeding 5000ms (5 seconds)

**Query Performance Baselines:**
| Operation | Expected Duration | Slow Threshold | Critical Threshold |
|-----------|------------------|----------------|-------------------|
| `Note.findUnique` | <50ms | >200ms | >1000ms |
| `Note.findMany` (all user notes) | <200ms | >500ms | >2000ms |
| `Note.create` | <50ms | >200ms | >1000ms |
| `Note.update` | <50ms | >200ms | >1000ms |
| `Note.delete` | <30ms | >100ms | >500ms |
| `User.findUnique` | <30ms | >100ms | >500ms |

**How to Monitor:**
```bash
# Real-time slow query monitoring
tail -f logs/*.log | grep "slow\":true" | jq '{time: .time, model: .model, duration: .duration}'

# Daily slow query report
grep "slow\":true" logs/$(date +%Y-%m-%d).log | \
  jq '{model: .model, operation: .operation, duration: .duration}' | \
  jq -s 'group_by(.model) | map({model: .[0].model, count: length, avg_duration: (map(.duration) | add / length)})'

# Query operation distribution
grep "module\":\"database" logs/*.log | \
  jq .operation | \
  sort | uniq -c | sort -nr
```

**Performance Optimization Triggers:**
- If >5% of queries are slow (>1000ms) → Investigate indexes
- If specific operation consistently slow → Optimize query
- If query count increasing exponentially → Check for N+1 queries
- If connection pool errors → Increase pool size

---

### Rate Limiting Analytics

**Configuration:** `src/lib/ratelimit.ts:86-121`

**Rate Limiters:**

1. **General API Rate Limiter**
   - Limit: 10 requests per 10 seconds
   - Identifier: IP address
   - Prefix: `ratelimit:api`
   - Implementation: Sliding window (Upstash Redis)

2. **AI Endpoint Rate Limiter**
   - Limit: 5 requests per 30 seconds
   - Identifier: User ID
   - Prefix: `ratelimit:ai`
   - Purpose: Prevent OpenAI API cost explosion

3. **Auth Endpoint Rate Limiter**
   - Limit: 5 attempts per 15 minutes
   - Identifier: IP address
   - Prefix: `ratelimit:auth`
   - Purpose: Brute force protection

**Monitoring Dashboard:**
- Location: https://console.upstash.com/
- Metrics available:
  - Total requests
  - Blocked requests (rate limit hit)
  - Unique identifiers
  - Hit rate (requests vs limits)
  - Geographic distribution

**Fallback Behavior:**
- Primary: Upstash Redis (distributed)
- Fallback: In-memory rate limiter (`src/lib/ratelimit.ts:41-67`)
- Fallback triggers: Redis connection failure, misconfiguration
- Warning logged: If Redis unavailable in production (line 124-130)

**Alert Conditions:**
```bash
# High rate limit violation rate (>20%)
grep "Too many.*requests" logs/*.log | wc -l

# Redis fallback in production (WARNING)
grep "WARNING: Upstash Redis is not configured" logs/*.log

# Specific user hitting AI limits repeatedly
grep "aiRatelimit" logs/*.log | \
  jq '.userId' | \
  sort | uniq -c | sort -nr | head -10

# IP addresses hitting auth limits (potential brute force)
grep "authRatelimit" logs/*.log | \
  jq '.ip' | \
  sort | uniq -c | sort -nr | head -10
```

**Upstash Redis Health Check:**
```bash
# Test connectivity
curl https://your-redis-url.upstash.io/ping \
  -H "Authorization: Bearer $UPSTASH_REDIS_REST_TOKEN"

# Expected response: "PONG"
```

---

### Error Tracking

**Error Logging Configuration:** `src/lib/logger.ts:56-60`

**Error Serialization:**
- Stack traces captured automatically
- Context preserved (request ID, module, timestamp)
- Sensitive data redacted (passwords, tokens)

**Error Categories:**

1. **Authentication Errors**
   - Module: `authLogger`
   - Common: "You must be logged in", session expired, invalid credentials
   - File: `src/actions/users.ts`, `src/auth/server.ts`

2. **Database Errors**
   - Module: `dbLogger`
   - Common: Unique constraint violation, foreign key constraint, connection pool exhausted
   - File: `src/db/prisma.ts`, `src/actions/notes.ts`

3. **API Errors**
   - Module: `apiLogger` or `aiLogger`
   - Common: OpenAI 429 (rate limit), 500 (server error), timeout
   - File: `src/actions/notes.ts:92-170`

4. **Validation Errors**
   - Module: `securityLogger`
   - Common: Character limit exceeded, XSS attempt, prompt injection
   - File: `src/lib/sanitize.ts`, `src/actions/notes.ts:54-57`

**Error Query Commands:**
```bash
# All errors in last hour
grep "level\":\"error" logs/*.log | \
  grep "$(date -u -v-1H '+%Y-%m-%dT%H')" | \
  jq

# Error rate by module
grep "level\":\"error" logs/*.log | \
  jq .module | \
  sort | uniq -c | sort -nr

# Specific error message pattern
grep "level\":\"error" logs/*.log | \
  grep "OpenAI" | \
  jq '{time: .time, msg: .msg, err: .err.message}'

# Stack traces
grep "level\":\"error" logs/*.log | \
  jq '.err.stack' | \
  head -1
```

**Alert Thresholds:**
- **Critical:** >10 errors per minute (investigate immediately)
- **Warning:** >50 errors per hour (investigate within 30 minutes)
- **Info:** <10 errors per hour (normal - log for analysis)

---

### Health Checks

**Application Health Endpoints:**

1. **Basic Health Check**
   ```bash
   # Check if app is responding
   curl https://goat-notes.app/
   # Expected: 200 OK with HTML
   ```

2. **Database Connectivity**
   ```typescript
   // Test in Prisma Studio or SQL editor
   SELECT 1;
   // Expected: Returns 1 (database reachable)
   ```

3. **Supabase Auth Service**
   ```bash
   # Check Supabase status
   curl https://status.supabase.com/
   # Check auth endpoint
   curl https://your-project.supabase.co/auth/v1/health
   ```

4. **OpenAI API Reachability**
   ```bash
   curl https://api.openai.com/v1/models \
     -H "Authorization: Bearer $OPENAI_API_KEY"
   # Expected: 200 OK with list of models
   ```

5. **Upstash Redis Connectivity**
   ```bash
   curl https://your-redis-url.upstash.io/ping \
     -H "Authorization: Bearer $UPSTASH_REDIS_REST_TOKEN"
   # Expected: "PONG"
   ```

**Health Check Script (for monitoring):**
```bash
#!/bin/bash
# health-check.sh

# App availability
STATUS=$(curl -s -o /dev/null -w "%{http_code}" https://goat-notes.app)
if [ "$STATUS" != "200" ]; then
  echo "ALERT: App unreachable (HTTP $STATUS)"
fi

# Database connectivity
DB_CHECK=$(echo "SELECT 1" | psql $DATABASE_URL -t)
if [ "$DB_CHECK" != "1" ]; then
  echo "ALERT: Database unreachable"
fi

# Redis connectivity
REDIS_CHECK=$(curl -s https://your-redis.upstash.io/ping \
  -H "Authorization: Bearer $UPSTASH_REDIS_REST_TOKEN")
if [ "$REDIS_CHECK" != "\"PONG\"" ]; then
  echo "WARNING: Redis unreachable (falling back to in-memory)"
fi

# OpenAI API
OPENAI_CHECK=$(curl -s -o /dev/null -w "%{http_code}" \
  https://api.openai.com/v1/models \
  -H "Authorization: Bearer $OPENAI_API_KEY")
if [ "$OPENAI_CHECK" != "200" ]; then
  echo "WARNING: OpenAI API unreachable (HTTP $OPENAI_CHECK)"
fi

echo "Health check complete"
```

**Monitoring Schedule:**
- **Production:** Every 5 minutes
- **Staging:** Every 15 minutes
- **Development:** Manual only

---

### Key Metrics to Monitor

**User Activity Metrics:**
```bash
# Note creation rate (per hour)
grep "createNoteAction" logs/*.log | \
  jq -r .time | \
  cut -d'T' -f2 | \
  cut -d':' -f1 | \
  sort | uniq -c

# Note update rate (per hour)
grep "updateNoteAction" logs/*.log | \
  jq -r .time | \
  cut -d'T' -f2 | \
  cut -d':' -f1 | \
  sort | uniq -c

# AI query rate (per hour)
grep "askAIAboutNotesAction" logs/*.log | \
  jq -r .time | \
  cut -d'T' -f2 | \
  cut -d':' -f1 | \
  sort | uniq -c

# Active users (unique user IDs per day)
grep "userId" logs/*.log | \
  jq -r .userId | \
  sort | uniq | wc -l
```

**Performance Metrics:**
```bash
# Average query duration
grep "module\":\"database" logs/*.log | \
  jq .duration | \
  awk '{sum+=$1; count++} END {print sum/count "ms"}'

# 95th percentile query duration
grep "module\":\"database" logs/*.log | \
  jq .duration | \
  sort -n | \
  awk 'BEGIN{c=0} {d[c++]=$1} END{print d[int(c*0.95)] "ms"}'

# Slow query count
grep "slow\":true" logs/*.log | wc -l
```

**Error Metrics:**
```bash
# Error rate (errors per hour)
grep "level\":\"error" logs/*.log | \
  jq -r .time | \
  cut -d'T' -f2 | \
  cut -d':' -f1 | \
  sort | uniq -c

# Top error messages
grep "level\":\"error" logs/*.log | \
  jq -r .msg | \
  sort | uniq -c | sort -nr | head -10

# Module with most errors
grep "level\":\"error" logs/*.log | \
  jq -r .module | \
  sort | uniq -c | sort -nr
```

**Security Metrics:**
```bash
# Rate limit violations (per hour)
grep "Too many.*requests" logs/*.log | \
  jq -r .time | \
  cut -d'T' -f2 | \
  cut -d':' -f1 | \
  sort | uniq -c

# XSS attempts detected
grep "FILTERED\|REDACTED" logs/*.log | wc -l

# Failed login attempts (per hour)
grep "loginAction" logs/*.log | \
  grep "error" | \
  jq -r .time | \
  cut -d'T' -f2 | \
  cut -d':' -f1 | \
  sort | uniq -c
```

---

### Alert Configuration Recommendations

**Critical Alerts (Immediate Notification):**
- [ ] Error rate >10 errors/minute for 5 minutes
- [ ] Database connection pool exhausted
- [ ] OpenAI API down (all requests failing)
- [ ] Upstash Redis down AND in-memory fallback failing
- [ ] >50% of requests returning 5xx status codes
- [ ] Security incident detected (XSS, SQL injection attempt)

**Warning Alerts (Within 30 Minutes):**
- [ ] Error rate >50 errors/hour sustained for 1 hour
- [ ] >10% of database queries are slow (>1000ms)
- [ ] Rate limit hit rate >20% (legitimate traffic being blocked)
- [ ] AI query failure rate >10%
- [ ] Authentication failure rate >5%

**Info Alerts (Daily Summary):**
- [ ] Daily active user count
- [ ] Total notes created/updated/deleted
- [ ] Average query performance
- [ ] Rate limit statistics
- [ ] Error summary by module

---

## Quick Reference: Log Queries

### Find User Activity
```bash
# All actions by specific user
grep "userId\":\"user-id-123" logs/*.log | jq

# User's recent notes
grep "userId\":\"user-id-123" logs/*.log | \
  grep "Note" | \
  jq '{time: .time, operation: .operation}'
```

### Find Request Details
```bash
# Full request lifecycle
grep "req_1234567890" logs/*.log | \
  jq -r '"\(.time) [\(.module)] \(.level): \(.msg)"' | \
  sort

# Request with errors only
grep "req_1234567890" logs/*.log | \
  grep "level\":\"error" | \
  jq
```

### Find Performance Issues
```bash
# Slowest queries today
grep "slow\":true" logs/$(date +%Y-%m-%d).log | \
  jq '{model: .model, operation: .operation, duration: .duration}' | \
  sort -k3 -nr | head -20

# Queries by duration range
grep "module\":\"database" logs/*.log | \
  jq 'select(.duration > 500 and .duration < 1000) | {time: .time, model: .model, duration: .duration}'
```

### Find Security Events
```bash
# Rate limit violations
grep "Too many" logs/*.log | \
  jq '{time: .time, ip: .ip, endpoint: .endpoint}'

# Sanitization filters triggered
grep "FILTERED" logs/*.log | \
  jq '{time: .time, userId: .userId, content: .content}'

# Failed authentication attempts
grep "loginAction" logs/*.log | \
  grep "error" | \
  jq '{time: .time, ip: .ip, email: .email}'
```

---

## Additional Resources

### Documentation References
- **README.md:** Comprehensive feature documentation, architecture decisions, troubleshooting
- **SECURITY.md:** Security vulnerability reporting (if exists)
- **docs/security.md:** Detailed security documentation
- **docs/database-monitoring.md:** Database monitoring guide
- **docs/vercel-setup.md:** Deployment configuration

### Code References
- **Server Actions:** `src/actions/notes.ts`, `src/actions/users.ts`
- **Middleware:** `src/middleware.ts`
- **Security:** `src/lib/sanitize.ts`, `src/lib/ratelimit.ts`, `src/lib/logger.ts`
- **Database:** `src/db/prisma.ts`, `src/db/schema.prisma`
- **Tests:** `src/__tests__/`, `src/actions/__tests__/`

### External Service Status Pages
- **OpenAI:** https://status.openai.com
- **Supabase:** https://status.supabase.com
- **Upstash:** https://status.upstash.com
- **Vercel:** https://www.vercel-status.com

### Dashboards
- **Vercel:** https://vercel.com/dashboard
- **Supabase:** https://app.supabase.com
- **Upstash:** https://console.upstash.com
- **OpenAI:** https://platform.openai.com

---

## Support Team Onboarding Checklist

New support engineers should complete the following:

- [ ] Read README.md thoroughly (understand features and architecture)
- [ ] Set up local development environment (follow "Getting Started" in README)
- [ ] Run all tests locally (`pnpm test`)
- [ ] Create test user account and explore all features
- [ ] Practice log queries using examples in this playbook
- [ ] Review Prisma schema (`src/db/schema.prisma`)
- [ ] Understand sanitization logic (`src/lib/sanitize.ts`)
- [ ] Review rate limiting configuration (`src/lib/ratelimit.ts`)
- [ ] Access all external dashboards (Vercel, Supabase, Upstash, OpenAI)
- [ ] Shadow experienced support engineer for 1 week
- [ ] Participate in incident response drill
- [ ] Review recent incident postmortems (if any exist)

---

## Feedback and Improvements

This playbook is a living document. If you encounter:
- Issues not covered in this playbook → Add new section
- Outdated information → Update immediately
- More efficient troubleshooting method → Document it
- Common user questions → Add to FAQ section

**Last Updated:** 2024-01-15
**Maintained by:** Technical Support Team
**Review Schedule:** Quarterly (or after major incidents)
