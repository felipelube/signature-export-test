# Signature export test

A single page that checks whether a browser saves a drawn signature as a JPEG when asked to (`canvas.toDataURL("image/jpeg")`), or falls back to another format.

Open it at https://felipelube.github.io/signature-export-test/, tap **Run automatic test**, sign in the box a few times, then tap **Share results**.

Everything runs in the browser. Nothing is sent anywhere unless you share the results yourself. Totals are kept in the browser's local storage so repeat visits add up.

The pad is [signature_pad](https://github.com/szimek/signature_pad) 5.1.3 (MIT license), inlined in `index.html`.
