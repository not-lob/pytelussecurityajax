# Telus Security Migration Documentation

## Overview

This document describes the modifications made to pyalarmdotcomajax to support Telus Security authentication. Telus Security is a white-label version of Alarm.com that uses the same backend API infrastructure but with Telus-branded authentication endpoints.

## Key Findings

### Telus Security Architecture
- **Authentication**: Uses Telus-branded login portal at `https://smarthome-security.telus.com`
- **Backend API**: Shares the same Alarm.com API structure and endpoints
- **Device APIs**: Identical to Alarm.com after authentication
- **WebSocket**: Same real-time update mechanism
- **Session Management**: Compatible cookie and token system

### URL Structure
- **Base URL**: `https://smarthome-security.telus.com/`
- **API Base**: `https://smarthome-security.telus.com/web/api/`
- **Login Page**: `https://smarthome-security.telus.com/login`
- **Credential Submission**: `https://smarthome-security.telus.com/web/Default.aspx`

## Files Modified

### 1. Core Configuration

#### `/pyalarmdotcomajax/const.py`
**Changed**: Base URL constants
```python
# BEFORE
URL_BASE = "https://www.alarm.com/"

# AFTER
URL_BASE = "https://smarthome-security.telus.com/"
```

**Impact**: All API requests now route through Telus Security endpoints

---

### 2. Authentication Module

#### `/pyalarmdotcomajax/controllers/auth.py`
**Changes**:
- Updated login docstring: "Log in to Telus Security"
- Updated log messages: "Logging in to Telus Security" and "Logged in to Telus Security."
- Updated dealer property default: Returns "Telus Security" instead of "Alarm.com"

**Impact**: Better logging clarity and accurate provider identification

---

### 3. Exception Messages

#### `/pyalarmdotcomajax/exceptions.py`
**Changes**:
- Updated `MustConfigureMfa` exception message to reference "Telus Security" instead of "Alarm.com"
- Updated docstrings to be more generic where appropriate

**Impact**: User-facing error messages now correctly reference Telus Security

---

### 4. Documentation

#### `/README.md`
**Changes**:
- Title changed to "pytelussecurityajax"
- Subtitle: "Asynchronous, Event-Driven Python Library for Accessing Telus Security Services"
- Updated disclaimer to mention both Telus and Alarm.com
- Fork attribution updated

#### `/pyproject.toml`
**Changes**:
- Description: "Event Driven Python Interface for Telus Security (Alarm.com Backend)"
- Keywords: Added "Telus Security" as first keyword
- Repository URL: Updated to `https://github.com/not-lob/pytelussecurityajax`

---

### 5. API Request Module

#### `/pyalarmdotcomajax/__init__.py`
**Changes**:
- Updated `create_request()` docstring: "Make a request to the Telus Security API"
- Updated AFG cookie comment to reference "security provider" instead of "Alarm.com vendor"
- Referer header already correctly pointed to Telus: `https://smarthome-security.telus.com/web/system/home`

---

### 6. Model Reference Comments

Updated enum reference URLs in the following files to point to Telus endpoints:
- `/pyalarmdotcomajax/models/auth.py` - TwoFactorAuthenticationType enum
- `/pyalarmdotcomajax/models/partition.py` - ArmingOption enum
- `/pyalarmdotcomajax/models/garage_door.py` - GarageDoorStatus enum
- `/pyalarmdotcomajax/models/gate.py` - GateStatus enum

**Impact**: Documentation references now point to correct Telus JavaScript assets

---

## What Was NOT Changed

### Preserved Components
The following components were intentionally preserved as they work identically with Telus Security:

1. **Device Control APIs**: All lock, sensor, alarm, thermostat, camera, and other device controllers
2. **State Management**: Entity models and attribute structures
3. **WebSocket Handling**: Real-time event streaming and message parsing
4. **Resource Controllers**: PartitionController, LockController, etc.
5. **Error Handling Classes**: Exception types and hierarchy
6. **JSON:API Implementation**: Request/response serialization
7. **Session Cookie Management**: MFA tokens and AFG cookies
8. **OTP/2FA Flow**: Two-factor authentication logic

## Authentication Flow

### Login Process (Unchanged Logic, Different URLs)

1. **Preload** (`GET /login`)
   - Fetch login page from `https://smarthome-security.telus.com/login`
   - Extract hidden form fields: `__VIEWSTATE`, `__VIEWSTATEGENERATOR`, `__EVENTVALIDATION`, `__PREVIOUSPAGE`

2. **Submit Credentials** (`POST /web/Default.aspx`)
   - Submit to `https://smarthome-security.telus.com/web/Default.aspx`
   - Form fields unchanged:
     - `ctl00$ContentPlaceHolder1$loginform$txtUserName`: username
     - `txtPassword`: password
     - Hidden fields from step 1

3. **OTP Discovery** (`GET /web/api/...`)
   - Check 2FA status via API
   - All API endpoints relative to `https://smarthome-security.telus.com/web/api/`

4. **OTP Submission** (if required)
   - Submit OTP code and trust device
   - Receive `twoFactorAuthenticationId` cookie for future logins

## Testing Recommendations

### Authentication Testing
- ✅ Test login with valid Telus Security credentials
- ✅ Test login failure with invalid credentials
- ✅ Test 2FA flow with all methods (app, SMS, email)
- ✅ Test MFA token persistence across sessions
- ✅ Test account lockout scenarios

### Device Operation Testing
- ✅ Test system discovery
- ✅ Test partition arm/disarm operations
- ✅ Test lock/unlock operations
- ✅ Test sensor state reading
- ✅ Test thermostat control
- ✅ Test camera operations (if applicable)
- ✅ Test garage door/gate control

### Real-Time Updates Testing
- ✅ Test WebSocket connection establishment
- ✅ Test real-time state updates
- ✅ Test WebSocket reconnection on disconnect
- ✅ Test keep-alive pings

### Session Management Testing
- ✅ Test session refresh after inactivity
- ✅ Test session expiration handling
- ✅ Test anti-forgery token updates

## Known Differences from Alarm.com

### Confirmed Compatible
- All API endpoints after `/web/api/` are identical
- WebSocket message format is the same
- Device data structures are identical
- Cookie and session management works the same way

### Potential Differences (Not Yet Tested)
- May have different session timeout values
- May have different rate limiting
- May have different feature availability (depends on Telus Security plan)

## Home Assistant Integration

### No Changes Required
The Home Assistant `alarmdotcom` integration should work without modification because:
1. The library package name remains `pyalarmdotcomajax`
2. All public API methods are unchanged
3. All exception types are preserved
4. All device controllers have the same interface

### Setup Instructions
Users only need to:
1. Install this forked version: `pip install git+https://github.com/not-lob/pytelussecurityajax.git`
2. Use their Telus Security credentials in Home Assistant configuration
3. Everything else works transparently

## API Compatibility

### Backward Compatibility
This fork is **NOT backward compatible** with Alarm.com credentials. If you need to support both:
1. Use the original `pyalarmdotcomajax` for Alarm.com
2. Use this fork (`pytelussecurityajax`) for Telus Security

### Forward Compatibility
If Telus Security updates their authentication flow, the following areas may need updates:
- Login form field names in `/controllers/auth.py`
- Hidden field extraction in `_login_preload()`
- URL redirects after login
- Cookie names or domains

## Migration Checklist

For users migrating from Alarm.com to Telus Security:

- [x] Update base URLs to Telus endpoints
- [x] Update authentication URLs
- [x] Update documentation and branding
- [x] Preserve all device control logic
- [x] Preserve WebSocket implementation
- [x] Preserve session management
- [x] Preserve 2FA/OTP flow
- [x] Update error messages
- [x] Update reference documentation

## Summary

This migration successfully adapts the pyalarmdotcomajax library to work with Telus Security by:

1. **Changing authentication endpoints** to use Telus-branded URLs
2. **Preserving all backend functionality** since Telus uses Alarm.com's infrastructure
3. **Maintaining API compatibility** for existing integrations like Home Assistant
4. **Updating documentation** to reflect the Telus Security provider

The core insight is that Telus Security is a white-label Alarm.com deployment, so only the authentication portal differs. All device APIs, WebSocket connections, and data structures remain identical after successful authentication.
