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
| Link for your tenants (personal) | https://makhayax.github.io/mx/join?code=… |
| Viewing times for your room (personal) | https://makhayax.github.io/mx/viewing?code=… |

## For tenants

| What | Link |
|---|---|
| Find a room | https://makhayax.github.io/mx/find-room |
| Find a room in Telegram | https://t.me/MakhayaX_bot?start=find |
| Check a room before you pay | https://makhayax.github.io/mx/check-room |
| Check a room in Telegram | https://t.me/MakhayaX_bot?start=check |
| Register in your landlord's room (your landlord shares it) | https://makhayax.github.io/mx/join?code=… |
| My MakhayaX: agree, send slips, receipts, sign the lease (personal) | https://makhayax.github.io/mx/me?code=… |
| Viewing times (personal) | https://makhayax.github.io/mx/viewing?code=… |
| I'm moving out | https://t.me/MakhayaX_bot?start=move |
| Moving-out form (personal) | https://makhayax.github.io/mx/moving-out?code=… |
| Move-in / move-out checklist (personal) | https://makhayax.github.io/mx/checklist?code=… |
| Rate a neighbour who is moving out (personal) | https://makhayax.github.io/mx/rate?code=… |

**Personal links** end in `?code=…`. MakhayaX makes them for one person, so never share someone's personal link with anyone else. To make a long app link short, keep everything after `page=me&` (or `page=join&`, and so on) and put it after the short link, e.g. `https://makhayax.github.io/mx/me?code=…`.

## How the short links work

`find-room`, `list-room`, `account` and `register` are their own folders. Every other short link is handled by `404.html`, which reads the name and the code and opens the app. If the app ever gets a new deployment URL, update it in `404.html`, `index.html` and each folder's `index.html`.

App (Google Apps Script):

https://script.google.com/macros/s/AKfycbyXSvC_VA6iqN4_n1MBg5mlNAr7U6-TK22gBS6STRU81-V0iXxQxKCjr72Wv7qi4FGQ-w/exec

## Contact

WhatsApp: +27 68 480 4970 · Email: makhayax0@gmail.com
