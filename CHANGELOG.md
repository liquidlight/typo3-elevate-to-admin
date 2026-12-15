# 2.5.0

**15th December 2026**

#### Fix

- Block elevation via a spoofed `TYPO3-Context` header (TYPO3-CORE-SA-2026-040) (#19)

#### Dependencies

- Require TYPO3 13.4.42+ or 14.3.14+ (#19)

# 2.4.0

**4th November 2026**

#### Feature

- Use TYPO3 native "sudo mode" to elevate to admin: Better styling, less custom code and no password on dev (#16)

# 2.3.1

**16th October 2026**

#### Fix

- Set `backend` as a JavaScript dependency and remove specific backend JS files (#15)

# 2.3.0

**19th August 2026**

#### Feature

- Add support for TYPO3 v14 (#12)

# 2.2.0

**25th September 2025**

#### Refactor

- Rename extension to `ll_elevate_to_admin` to fit with Liquid Light conventions

# 2.1.0

**23rd September 2025**

#### Features

- Allow potential admins to login when backend is locked for editors (#1)
- Update `options` field when elevating to avoid duplicate page tree (#7)

#### Fix

- Admin status cleared when logging out (#5)

# 2.0.0

**17th September 2025**

#### Dependencies

- Drop TYPO3 11 support
- Add TYPO3 12 & 13 support
- Refactor to take advantage of PHP 8.2

#### Feature

- Add logging to trace admin elevations

#### Fix

- Fix heading title on drop down

# 1.0.0

**13th September 2025**

- Initial release
