# Facet

[Facet](https://github.com/jesposito/Facet) lets you publish a personal website and portfolio.
You can share selected projects with a client or send a recruiter an unlisted link to your resume.

For the first login, open the Facet container shell and run **cat /data/.admin-credentials**.
Sign in through the Admin portal, change the password in Settings and delete the credentials file.

Back up both datasets together. Data contains the database and encryption key.
Uploads contains your images and documents. For host paths, give the configured user
and group write access to both directories before starting Facet.

If you use a reverse proxy, set App URL to the public address. Forward requests to the
published WebUI port, or to port 8080 if the proxy shares a Docker network with Facet.
