# Putting It All Together

TryHackMe, Pre Security > How The Web Works | 2026-10-06

## Situation

The final room of How The Web Works. It ties the web components from earlier rooms to the supporting infrastructure.

## Task

Understand how a request to a website travels through all the components.

## Action

### Other components

- **Load balancer:** receives requests first and forwards them to one of several servers (round-robin or weighted). Health checks stop traffic to servers that don't respond.
- **CDN:** hosts static files (JS, CSS, images, video) worldwide and serves them from the nearest server.
- **Database:** where web servers store and recall data (MySQL, MSSQL, MongoDB, Postgres).
- **WAF:** sits between the request and the web server, blocking suspected attacks, bots and floods (rate limiting).

### How web servers work

- Web server software (Apache, Nginx, IIS, NodeJS) delivers files from a root directory (/var/www/html on Linux, C:\inetpub\wwwroot on Windows).
- Virtual hosts let one server host multiple sites by matching the hostname in the HTTP headers. No match serves the default site.
- Static content doesn't change. Dynamic content changes per request and is produced by the backend (PHP, Python, Ruby, NodeJS, Perl). The client only sees the HTML it outputs.

## Result

A request passes through a WAF, load balancer, web server and database, while a CDN offloads static files. The backend is where much of the security risk sits.

## Key terms

load balancer, health check, round-robin, CDN, WAF, rate limiting, virtual host, root directory, static vs dynamic content, frontend vs backend
