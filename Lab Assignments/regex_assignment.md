# Regular Expressions Assignment Solutions

---

## Q1 — Letters-Only Word

**Regex:** `/^[A-Za-z]+$/m`

**Explanation:** Anchors (`^` and `$`) ensure the entire string is matched. `[A-Za-z]` covers uppercase and lowercase letters. The `+` requires one or more characters. No hyphens, apostrophes, digits, or spaces are allowed.

| Test String | Expected Result |
|-------------|-----------------|
| `Hello` | ✓ Match |
| `world` | ✓ Match |
| `ABC` | ✓ Match |
| `don't` | ✗ No Match |
| `well-being` | ✗ No Match |
| `hello world` | ✗ No Match |
| `123` | ✗ No Match |

---

## Q2 — Valid Binary Number

**Regex:** `/^[01]+$/m`

**Explanation:** Matches one or more `0`s and `1`s only. Anchors enforce that the full string contains nothing else.

| Test String | Expected Result |
|-------------|-----------------|
| `0` | ✓ Match |
| `1` | ✓ Match |
| `101` | ✓ Match |
| `0011` | ✓ Match |
| `2` | ✗ No Match |
| `abc` | ✗ No Match |
| `10 1` | ✗ No Match |

---

## Q3 — US Postal Code

**Regex:** `/^\d{5}(-\d{4})?$/m`

**Explanation:** Five digits are required. Optionally followed by a hyphen and exactly four more digits (ZIP+4 format). The `?` makes the second group optional.

| Test String | Expected Result |
|-------------|-----------------|
| `12345` | ✓ Match |
| `90210` | ✓ Match |
| `12345-6789` | ✓ Match |
| `00000-0000` | ✓ Match |
| `1234` | ✗ No Match |
| `123456` | ✗ No Match |
| `12345-678` | ✗ No Match |
| `abcde` | ✗ No Match |

---

## Q4 — Unix Username

**Regex:** `/^[a-z][a-z0-9_-]*$/m`

**Explanation:** Must start with a lowercase letter `[a-z]`. Remaining characters (`*` = zero or more) may be lowercase letters, digits, underscores, or hyphens. Uppercase letters are not permitted.

| Test String | Expected Result |
|-------------|-----------------|
| `alice` | ✓ Match |
| `bob123` | ✓ Match |
| `user_name` | ✓ Match |
| `my-user` | ✓ Match |
| `Alice` | ✗ No Match |
| `1user` | ✗ No Match |
| `_bad` | ✗ No Match |
| `user name` | ✗ No Match |

---

## Q5 — Hexadecimal Number

**Regex:** `/^0[xX][0-9A-Fa-f]+$/m`

**Explanation:** Must start with `0x` or `0X`, followed by at least one hex digit (`0–9`, `A–F` case-insensitive).

| Test String | Expected Result |
|-------------|-----------------|
| `0x1A` | ✓ Match |
| `0xFF` | ✓ Match |
| `0XDEADBEEF` | ✓ Match |
| `0x0` | ✓ Match |
| `FF` | ✗ No Match |
| `0x` | ✗ No Match |
| `0xGG` | ✗ No Match |
| `0b101` | ✗ No Match |

---

## Q6 — Hexadecimal Color Code

**Regex:** `/^#([0-9A-Fa-f]{6}|[0-9A-Fa-f]{3})$/m`

**Explanation:** Starts with `#`, then either exactly 6 or exactly 3 hex digits. The 6-digit alternative is listed first to prevent partial matching. The `|` operator separates the two valid lengths.

| Test String | Expected Result |
|-------------|-----------------|
| `#FFF` | ✓ Match |
| `#FFFFFF` | ✓ Match |
| `#CFA033` | ✓ Match |
| `#abc` | ✓ Match |
| `FFF` | ✗ No Match |
| `#FFFFF` | ✗ No Match |
| `#FFFFFFF` | ✗ No Match |
| `#GGG` | ✗ No Match |

---

## Q7 — Number (with optional sign, decimal, and comma grouping)

This regex was built in progressive steps as required by the assignment.

### Step 1 — Numbers only
**Regex:** `/^\d+$/m`

Matches one or more digits, nothing else.

### Step 2 — Optional leading sign
**Regex:** `/^[+\-]?\d+$/m`

Adds an optional `+` or `-` before the digits.

### Step 3 — Optional decimal point
**Regex:** `/^[+\-]?\d+(\.\d*)?$/m`

Adds an optional decimal point followed by zero or more digits.

### Step 4 — Comma grouping (final)
**Regex:** `/^[+\-]?((\d{1,3}(,\d{3})*|\d+)(\.\d*)?|\.\d+)$/m`

Adds comma-separated thousands grouping on the left side of the decimal. Also handles numbers that start with a decimal point (e.g., `.5`).

| Test String | Expected Result |
|-------------|-----------------|
| `42` | ✓ Match |
| `+3.14` | ✓ Match |
| `-1` | ✓ Match |
| `.5` | ✓ Match |
| `1,234,567` | ✓ Match |
| `1,234.56` | ✓ Match |
| `-1,000,000.00` | ✓ Match |
| `0.` | ✓ Match |
| `1,23` | ✗ No Match |
| `12,34,5` | ✗ No Match |
| `1.2.3` | ✗ No Match |
| `--5` | ✗ No Match |

---

## Q8 — Phone Number

**Regex:** `/^\(\d{3}\) \d{3}-\d{4}$/m`

**Explanation:** Area code in parentheses (escaped as `\(` and `\)`), then a literal space, then 3 digits, a hyphen, and 4 digits. Enforces exactly this format.

| Test String | Expected Result |
|-------------|-----------------|
| `(800) 555-1234` | ✓ Match |
| `(212) 867-5309` | ✓ Match |
| `(000) 000-0000` | ✓ Match |
| `800-555-1234` | ✗ No Match |
| `(800)555-1234` | ✗ No Match |
| `(80) 555-1234` | ✗ No Match |
| `555-1234` | ✗ No Match |

---

## Q9 — Email Address

**Regex:** `/^[^\s@]+@[^\s@]+\.[^\s@]+$/m`

**Explanation:** Local part: one or more characters that are not whitespace or `@`. Then a literal `@`. Domain: at least one segment, a dot, and a TLD. Captures the general shape of an email address without full RFC 2822/5322 compliance.

| Test String | Expected Result |
|-------------|-----------------|
| `user@example.com` | ✓ Match |
| `user.name+tag@domain.org` | ✓ Match |
| `a@b.co` | ✓ Match |
| `user@` | ✗ No Match |
| `@domain.com` | ✗ No Match |
| `user@@domain.com` | ✗ No Match |
| `nodomain` | ✗ No Match |
| `user @domain.com` | ✗ No Match |

---

## Q10 — URL (http/https)

**Regex:** `/^https?:\/\/([a-zA-Z0-9-]+\.)+[a-zA-Z]{2,}$/m`

**Explanation:** Must start with `http://` or `https://` (the `s?` makes the `s` optional). The domain consists of one or more groups of letters, digits, or hyphens followed by a dot, then a TLD of at least 2 letters. Paths following the domain (anything after `/`) are not matched per the assignment simplification.

| Test String | Expected Result |
|-------------|-----------------|
| `http://example.com` | ✓ Match |
| `https://www.google.com` | ✓ Match |
| `https://sub.domain.co.uk` | ✓ Match |
| `http://my-site.org` | ✓ Match |
| `ftp://example.com` | ✗ No Match |
| `http://` | ✗ No Match |
| `example.com` | ✗ No Match |
| `https://a` | ✗ No Match |
| `http://bad_domain.com` | ✗ No Match |
