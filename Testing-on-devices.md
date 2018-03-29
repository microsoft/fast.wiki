Testing local development code on physical devices

Localtunnel allows you to easily share a web service on your local development machine without messing with DNS and firewall settings.

Localtunnel will assign you a unique publicly accessible URL that will proxy all requests to your locally running web server.

Quickstart
1. Install Localtunnel globally (requires NodeJS):
```bash
$ npm install -g localtunnel
```
2. Start a web server on a local port (eg http://localhost:8000) and use the command line interface to request a tunnel to the local server:
```bash
$ lt --port 8000
```	
3. You will receive a URL, for example https://gqgh.localtunnel.me, that you can share with anyone for as long as your local instance remains active. Any requests will be routed to your local service at the specified port.
