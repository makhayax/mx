# MakhayaX (v2.25.29)

Short links for MakhayaX: township rentals made simple. Send these to landlords and tenants.

## For landlords

| What | Link |
|---|---|
| List a room | https://makhayax.github.io/mx/list-room |
| List a room in Telegram (2 minutes) | https://t.me/MakhayaX_bot?start=list |
| Register as a landlord | https://makhayax.github.io/mx/landlord |
| See a demo dashboard | https://makhayax.github.io/mx/demo |
| My dashboard | https://makhayax.github.io/mx/dashboard |
| Link for your tenants (personal) | `makhayax.github.io/mx/join?code=` + the code MakhayaX sends |
| Viewing times for your room (personal) | `makhayax.github.io/mx/viewing?code=` + the code MakhayaX sends |

## For tenants

| What | Link |
|---|---|
| Find a room | https://makhayax.github.io/mx/find-room |
| Find a room in Telegram | https://t.me/MakhayaX_bot?start=find |
| Check a room before you pay | https://makhayax.github.io/mx/check-room |
| Check a room in Telegram | https://t.me/MakhayaX_bot?start=check |
| Register in your landlord's room (your landlord shares it) | `makhayax.github.io/mx/join?code=` + the code MakhayaX sends |
| My MakhayaX: agree, send slips, receipts, sign the lease (personal) | `makhayax.github.io/mx/me?code=` + the code MakhayaX sends |
| Viewing times (personal) | `makhayax.github.io/mx/viewing?code=` + the code MakhayaX sends |
| I'm moving out (no Telegram needed: WhatsApp us and we send your moving-out link) | https://wa.me/27684804970?text=Hi%20MakhayaX%2C%20I%27m%20moving%20out |
| Moving-out form (personal) | `makhayax.github.io/mx/moving-out?code=` + the code MakhayaX sends |
| Move-in / move-out checklist (personal) | `makhayax.github.io/mx/checklist?code=` + the code MakhayaX sends |
| Rate a neighbour who is moving out (personal) | `makhayax.github.io/mx/rate?code=` + the code MakhayaX sends |

**Personal links** only work with the real code MakhayaX sends to that person (a viewing link, for example, is sent when a tenant asks to view a room). They end in `?code=…`. MakhayaX makes them for one person, so never share someone's personal link with anyone else. To make a long app link short, keep everything after `page=me&` (or `page=join&`, and so on) and put it after the short link, e.g. `https://makhayax.github.io/mx/me?code=…`.

## How the short links work

`find-room`, `list-room`, `account` and `register` are their own folders. Every other short link is handled by `404.html`, which reads the name and the code and opens the app. If the app ever gets a new deployment URL, update it in `404.html`, `index.html` and each folder's `index.html`.

App (Google Apps Script):

https://script.google.com/macros/s/AKfycbyXSvC_VA6iqN4_n1MBg5mlNAr7U6-TK22gBS6STRU81-V0iXxQxKCjr72Wv7qi4FGQ-w/exec

## Contact

WhatsApp: +27 68 480 4970 · Email: makhayax0@gmail.com
