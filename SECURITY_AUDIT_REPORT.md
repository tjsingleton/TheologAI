# Security Audit Report - TheologAI
**Date:** 2026-01-31
**Auditor:** Claude (Automated Security Evaluation)
**Repository:** TheologAI - Bible Study MCP Server
**Version:** 3.4.0

---

## Executive Summary

TheologAI is a Model Context Protocol (MCP) server for Bible study and theological research. This security audit evaluated the codebase for common vulnerabilities, insecure practices, and security best practices.

**Overall Security Rating:** ⚠️ **MEDIUM-HIGH RISK**

**Key Findings:**
- **1 CRITICAL** vulnerability requiring immediate attention
- **1 HIGH** severity transitive dependency vulnerability
- **1 MODERATE** severity transitive dependency vulnerability
- **Strong security posture** in application code (no SQL injection, XSS, command injection, or hardcoded secrets)
- **Recommended Actions:** Update dependencies immediately

---

## 🔴 CRITICAL Vulnerabilities

### 1. Outdated MCP SDK with Multiple High-Severity Vulnerabilities

**Severity:** CRITICAL
**Component:** `@modelcontextprotocol/sdk`
**Current Version:** 1.18.2
**Required Version:** >= 1.25.2

**Vulnerabilities:**

#### a) DNS Rebinding Protection Not Enabled by Default
- **CVE:** GHSA-w48q-cv73-mx4w
- **CWE:** CWE-350 (Relying on Reverse DNS Resolution for a Security-Critical Action), CWE-1188
- **Impact:** Attackers could potentially bypass same-origin policies through DNS rebinding attacks
- **Affected Versions:** < 1.24.0

#### b) Regular Expression Denial of Service (ReDoS)
- **CVE:** GHSA-8r9q-7v3j-jr4g
- **CWE:** CWE-1333 (Inefficient Regular Expression Complexity)
- **Impact:** Malicious input could cause catastrophic backtracking, leading to CPU exhaustion and service unavailability
- **Affected Versions:** < 1.25.2

**Recommendation:**
```bash
npm install @modelcontextprotocol/sdk@latest
npm audit fix
```

**Location:** `package.json:29`

---

## 🟠 HIGH Severity Issues

### 2. qs Dependency - DoS via Memory Exhaustion

**Severity:** HIGH
**Component:** `qs` (transitive dependency)
**CVE:** GHSA-6rw7-vpxm-498p
**CWE:** CWE-20 (Improper Input Validation)
**CVSS Score:** 7.5 (High)

**Description:**
The `qs` library's arrayLimit bypass in bracket notation allows attackers to cause denial of service through memory exhaustion.

**Impact:**
- Service unavailability
- Server resource exhaustion
- Potential crash under malicious input

**Affected Versions:** < 6.14.1

**Recommendation:**
```bash
npm update
npm audit fix
```

---

## 🟡 MODERATE Severity Issues

### 3. body-parser - URL Encoding DoS

**Severity:** MODERATE
**Component:** `body-parser` (transitive dependency)
**CVE:** GHSA-wqch-xfxh-vrr4
**CWE:** CWE-400 (Uncontrolled Resource Consumption)
**CVSS Score:** 5.3 (Medium)

**Description:**
body-parser is vulnerable to denial of service when URL encoding is used.

**Affected Versions:** 2.2.0

**Recommendation:**
```bash
npm update
npm audit fix
```

---

## ✅ Security Strengths

The application demonstrates strong security practices in several areas:

### 1. **No Hardcoded Secrets** ✅
- All API keys and sensitive configuration use environment variables
- `.env` file is properly excluded from version control (`.gitignore:3`)
- `.env.example` provided as template without real credentials

**Verified Files:**
- `src/adapters/esvApi.ts:50` - Uses `process.env.ESV_API_KEY`
- `src/index.ts:11` - Uses `process.env.PORT`
- `.gitignore:3` - Excludes `.env` file

### 2. **No Command Injection Vulnerabilities** ✅
- No usage of `child_process.exec()`, `spawn()`, or `eval()`
- All `regex.exec()` calls are safe (used for string parsing only)

**Verified:** Grep search found only safe regex operations in:
- `src/adapters/ccelCatalogScraper.ts:258-301`
- `src/adapters/ccelToc.ts:86-138`
- `src/adapters/esvApi.ts:256`

### 3. **No File System Vulnerabilities** ✅
- No direct file system operations (`fs.readFile`, `fs.writeFile`, etc.)
- All data loaded at startup from controlled local JSON files
- No user-controlled file paths

### 4. **No SQL/NoSQL Injection** ✅
- Application uses REST APIs exclusively (ESV, HelloAO, CCEL)
- No database connections
- All queries use parameterized URL construction (`URLSearchParams`)

**Example:** `src/adapters/esvApi.ts:80-86`

### 5. **No XSS Vulnerabilities** ✅
- No usage of `innerHTML`, `dangerouslySetInnerHTML`, or `document.write`
- HTML parsing uses safe string operations and regex
- Output format is plain text/markdown (not HTML)

**Verified:** Grep search found zero instances

### 6. **Proper Error Handling** ✅
- Custom error classes (`APIError`, `ValidationError`, `RateLimitError`)
- User-friendly error messages that don't leak sensitive data
- Generic error responses for external APIs

**Implementation:** `src/utils/errors.ts:22-33`

### 7. **Input Validation** ✅
- Bible reference format validation
- TypeScript strict mode enforced (`tsconfig.json`)
- MCP framework validates tool input against schemas

**Example:** `src/adapters/esvApi.ts:140-145`

### 8. **Secure HTML Parsing** ✅
- Manual HTML entity decoding (no DOM parser that could execute scripts)
- Script and style tags explicitly removed
- Content validation to detect JavaScript injection

**Implementation:** `src/adapters/ccelApi.ts:280-325`

---

## ⚠️ Security Concerns & Recommendations

### 1. **Wide Open CORS Policy**

**Severity:** Low (Informational)
**Location:** `src/index.ts:29,38`

**Current Implementation:**
```typescript
'Access-Control-Allow-Origin': '*'
```

**Issue:**
Allows any origin to make requests to the server. While acceptable for a localhost MCP server, this could be problematic if exposed to a network.

**Recommendation:**
- For local development: Current configuration is acceptable
- For network deployment: Restrict to specific origins:
  ```typescript
  'Access-Control-Allow-Origin': 'https://trusted-domain.com'
  ```

### 2. **Non-Cryptographic Session ID Generation**

**Severity:** Low
**Location:** `src/index.ts:16`

**Current Implementation:**
```typescript
sessionIdGenerator: () => Math.random().toString(36).substring(2, 15)
```

**Issue:**
`Math.random()` is not cryptographically secure and could be predictable.

**Recommendation:**
```typescript
import { randomUUID } from 'crypto';
sessionIdGenerator: () => randomUUID()
```

### 3. **No Rate Limiting Beyond API Providers**

**Severity:** Low
**Issue:**
Application relies on external API rate limits (ESV: 5000 verses/day) but has no internal rate limiting.

**Recommendation:**
- For production deployment, implement rate limiting middleware
- Consider using libraries like `express-rate-limit` if using Express

### 4. **Client IP Logging**

**Severity:** Informational
**Location:** `src/index.ts:23`

**Current Implementation:**
```typescript
const clientIP = req.headers['x-forwarded-for'] || req.connection.remoteAddress || 'unknown';
console.log(`[${timestamp}] ${req.method} ${req.url} - Client: ${clientIP}`);
```

**Privacy Consideration:**
Logging IP addresses could be a privacy concern depending on jurisdiction (GDPR, CCPA).

**Recommendation:**
- Add privacy policy
- Consider IP anonymization (e.g., mask last octet)
- Implement log retention policies

### 5. **No HTTPS Enforcement**

**Severity:** Low (acceptable for localhost)
**Issue:**
HTTP mode runs on plain HTTP without TLS.

**Recommendation:**
- Current setup is fine for localhost usage
- For network deployment, use reverse proxy (nginx) with TLS
- Document that PORT mode should only be used for local development

---

## 📊 Dependency Analysis

### Production Dependencies
```json
{
  "@modelcontextprotocol/sdk": "^1.18.2",  // ⚠️ OUTDATED - Update to 1.25.2+
  "@types/node": "^24.5.2",                // ✅ OK
  "dotenv": "^17.2.3",                     // ✅ OK
  "typescript": "^5.9.2"                   // ✅ OK
}
```

### Transitive Dependencies with Issues
- `body-parser@2.2.0` - ⚠️ DoS vulnerability
- `qs@<6.14.1` - ⚠️ Memory exhaustion DoS

**Fix Command:**
```bash
npm audit fix --force
```

---

## 🔒 Additional Security Best Practices

### Currently Implemented ✅
1. ✅ Environment variable configuration
2. ✅ `.gitignore` excludes sensitive files
3. ✅ TypeScript strict mode enabled
4. ✅ Error handling without information leakage
5. ✅ Input validation on all user inputs
6. ✅ No use of `eval()` or `Function()` constructor
7. ✅ Safe regex patterns (no ReDoS in application code)
8. ✅ Proper API key management

### Recommendations for Enhancement
1. ⚠️ **Add Security Headers** (if using HTTP mode for production):
   ```typescript
   'X-Content-Type-Options': 'nosniff',
   'X-Frame-Options': 'DENY',
   'X-XSS-Protection': '1; mode=block',
   'Strict-Transport-Security': 'max-age=31536000'
   ```

2. ⚠️ **Implement Request Validation Middleware**:
   - Content-Type validation
   - Request size limits (already handled by body-parser)
   - Schema validation for all inputs

3. ⚠️ **Add Structured Logging**:
   - Use structured logging library (e.g., `winston`, `pino`)
   - Implement log levels (debug, info, warn, error)
   - Sanitize logs to prevent log injection

4. ⚠️ **Security Testing**:
   - Add automated security testing (e.g., `npm audit` in CI/CD)
   - Consider SAST tools (e.g., `snyk`, `sonarqube`)
   - Regular dependency updates

---

## 📋 Remediation Checklist

### Immediate Actions (Priority: CRITICAL)
- [ ] Update `@modelcontextprotocol/sdk` to version >= 1.25.2
- [ ] Run `npm audit fix` to resolve transitive dependency issues
- [ ] Verify all tests pass after updates

### Short-term Actions (Priority: HIGH)
- [ ] Replace `Math.random()` with `crypto.randomUUID()` for session IDs
- [ ] Add security headers if using HTTP mode beyond localhost
- [ ] Document security considerations in README

### Long-term Actions (Priority: MEDIUM)
- [ ] Implement rate limiting for production deployments
- [ ] Add automated security testing to CI/CD pipeline
- [ ] Create security policy (SECURITY.md)
- [ ] Set up automated dependency update monitoring (e.g., Dependabot)

---

## 🎯 Conclusion

**Overall Assessment:**
The TheologAI application demonstrates **strong security practices in application code** with no SQL injection, XSS, command injection, or hardcoded credentials. However, **critical vulnerabilities exist in outdated dependencies** that must be addressed immediately.

**Risk Level Before Remediation:** ⚠️ **MEDIUM-HIGH**
**Risk Level After Remediation:** ✅ **LOW**

**Primary Recommendation:**
**Update all dependencies immediately**, particularly the `@modelcontextprotocol/sdk` package, to resolve critical security vulnerabilities.

**Command to Fix:**
```bash
npm install @modelcontextprotocol/sdk@latest
npm audit fix
npm test  # Verify everything still works
```

---

## 📞 Security Contact

If security vulnerabilities are discovered in this project, please report them responsibly:
- Open an issue at: https://github.com/tjsingleton/TheologAI/issues
- Label as: `security`

---

**Report Generated:** 2026-01-31
**Next Audit Recommended:** 2026-04-30 (90 days)
