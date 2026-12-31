# Ticket 001: Account locked out

**User:** Maria Lopez, Sales
**Computer:** PC01
**Status:** Resolved

**Problem:** Maria can't sign in. Windows says her account is locked out.

![Lockout message](../../screenshots/night-04-maria-locked-out.png)

**What I checked:**
- Her account was locked in Active Directory Users and Computers
- Event 4740 on DC01 showed the lockout came from PC01, her own computer

![Locked account in Active Directory](../../screenshots/night-04-maria-locked-ad.png)
![Lockout event](../../screenshots/night-04-lockout-event.png)

**Cause:** Too many wrong passwords on PC01.

**Fix:** Unlocked her account. No password reset was needed.

**Confirmed:** Maria signed in on PC01.

**Note:** On a real ticket, I'd verify the caller's identity before unlocking the account. If the lockout came from a computer they didn't recognize, I'd report it to security.
