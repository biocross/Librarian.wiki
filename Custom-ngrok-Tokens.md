By default, Librarian uses [ngrok](https://ngrok.com) tunneling to expose your local server to the internet using an HTTPS tunnel.

You can use your existing ngrok account with Librarian, by entering your account's access token during `librarian setup`.

### Why use a custom token

Creating an account on [ngrok](https://ngrok.com) and using a custom token let's you use [advanced features](https://ngrok.com/pricing) of ngrok, for example custom domains, reserved sub domains, among others. You can find the full details in their [pricing page](https://ngrok.com/pricing).

Also, to password protect Librarian's web interface when it's accessed over the internet, a custom ngrok is mandatory.

