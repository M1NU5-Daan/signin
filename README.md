# signin.m1nu5.com

Static page served by GitHub Pages at `signin.m1nu5.com` (DNS: CNAME `signin` -> `m1nu5-daan.github.io`).

It will be the fixed return address for "Sign in with Homey" in the M1NU5 browser page, which the Homey app serves.
It only forwards the one-time code to the Homey that started the sign-in, and only to Homey addresses. It holds no
secrets, and a code caught here is useless without the check value that stays in the browser that started it.
The app code lives in the private M1NU5 repo (`software/homey-app`).
