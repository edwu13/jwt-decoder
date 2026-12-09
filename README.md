# jwt-decoder
Simple client-side JWT decoder (like jwt.ms). No signature verification; nothing leaves the browser.

Paste a token: open the site, paste an ID or access token, and it decodes as you paste.
Pass a token in the address: go to https://edwu13.github.io/jwt-decoder/#id_token=<token>. 
This is the same route a sign-in redirect uses.
Use it as a redirect URI:  App registrations → your app → Authentication and add https://edwu13.github.io/jwt-decoder/ as a redirect URI. 
Ask for response_type=id_token (or token) with response_mode=fragment, 
and the decoder opens with the token already loaded. 
For ID tokens returned this way, Microsoft Entra ID also requires turning on "ID tokens" under implicit grant.
