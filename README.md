netlock
A quiet, profile-wide internet curfew for a child's phone, using NextDNS. Nothing is installed on the phone.
Setup
Go to script.new and paste in bridge.gs.
Project Settings → Script properties: add NEXTDNS_KEY, PROFILE_ID, TOKEN (a long random string) and optionally TZ (default Africa/Nairobi).
Run install() once and authorize. This creates a 5-minute trigger and allowlists script.google.com so the bridge stays reachable during curfew.
Deploy → New deployment → Web app → Execute as Me, access Anyone. Copy the /exec URL.
Open index.html, paste the URL and your TOKEN, then tap Connect.
Notes
The NextDNS key never leaves Google Apps Script, and the bridge only allows a fixed list of NextDNS calls.
The curfew runs from the trigger, so it works with the page closed. It blocks a list of TLDs (see TLDS in bridge.gs); a TLD missing from the list stays reachable.
Controls apply to the whole NextDNS profile, not to single devices.
DNS filtering can be bypassed by changing the phone's Private DNS setting or using a VPN. Tell your child a curfew exists.
