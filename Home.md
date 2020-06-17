Planning/brainstorming notes:

An MMO browser game. no real “graphics”. Just buttons and text. Maybe a clicker game? Or a city-builder. RPG-like with customizable skills/traits. Maybe some sort of economy and trading system for resources.

Key things could include:
- Backend, preferably a couple services (even if microservices are overkill for this specific project) for auth, game logic, etc.
- Database (preferably Postgres) to store account information, player/game states.
- Frontend in TypeScript (preferably, personally) but doesn’t have to be crazy.
- Using something like gRPC just for practice to talk between frontend and backend with HTTP2.
- Log aggregation using a free service like Papertrail.
- Maybe option to sign in with OAuth via Google/Github.
- Deployment can be Heroku free tier, because I don’t want any of us to pay for it. We can use the free tier of Travis CI too. Maybe a free Kubernetes hosting provider like Krucible or KubeSail.