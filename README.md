# Eventseasy

An event planner for the people putting it together and the people showing up. Pick a date, invite your guests and ask a few friends to help by making them managers. Everyone gets the same event page, with the details, a map, live chats and a place to share photos and videos afterward.

[Open Eventseasy](https://eventseasy.onrender.com/) · Next.js, Spring Boot, Go, Kafka and MongoDB

## What it does

| Part                          | What it's for                                                                                                                                                            |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Events**                    | Give your event a name, a start time and an end time. The dashboard keeps the events you host, manage and attend separate.                                               |
| **Guests and managers**       | Send email invitations with a personal note. See who's joined, follow up with anyone who hasn't, or remove someone from the event.                                       |
| **Overview**                  | See the invitation, date and time together. Hosts and managers can add notes about what to bring or when to arrive.                                                      |
| **Destination and landmarks** | Pin the venue on a map. Add nearby places with their own photos and notes, like the parking lot or the entrance to use.                                                  |
| **Live chat**                 | Start separate conversations for the same event. Keep the pickup plans in one chat and the last-minute questions in another. Open a chat later to read earlier messages. |
| **Media**                     | Share photos and videos. Hosts and managers can see who uploaded each file. Guests see the gallery without uploader names.                                               |
| **Settings**                  | Guests and managers can leave an event. Only the host can take it down for everyone.                                                                                     |

## Why I built this

“Where is it?” and “Which entrance do I use?” sound like the same question until you're standing on the wrong side of a building. A pin gets you to the venue. A photo of the gate and a line about where to park get you the rest of the way. I wanted those answers to be easy to find even after another hundred messages had gone by.

I also wanted to be able to hand off some of the work. If a friend is helping me organize an event, they should be able to fix the directions themselves. And when I go to an event they're hosting, I should be able to use the same account and just be a guest.

I started Eventseasy in January 2025 with sign-in, events and invitations. I added a Go WebSocket server that February and brought Kafka into the chat flow in June. In October 2026 I moved the API from NestJS to Spring Boot. By then the web app and the chat server both depended on the way the original API worked, right down to how it wrote an event ID into MongoDB.

## How it's built

```mermaid
flowchart LR
  Web["Next.js"] -->|HTTP| API["Spring Boot"]
  API -->|Event lists| Cache[("Redis")]
  API -->|Events and members| DB[("MongoDB")]
  API -->|Messages| K["Kafka"]
  K --> Go["Go chat server"]
  Go -->|WebSocket| Web
  Go -->|Chat history| DB
  Web -->|Signed uploads| Cloud["Cloudinary"]
  API -->|Verify uploads| Cloud
  Cloud -->|Stream requested media| API
```

| Part       | Choice                                                           | Why                                                                                                                        |
| ---------- | ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Web        | Next.js 13, React 18, TypeScript, Redux Toolkit and Tailwind CSS | Keep event lists and chat messages handy as you move between pages.                                                        |
| API        | Java 17 and Spring Boot 3.5                                      | Handle sign-in, invitations, membership, event details and media permissions in one service.                               |
| Data       | MongoDB and Redis                                                | MongoDB holds the records. Redis caches each person's event list so opening the dashboard doesn't repeat the same queries. |
| Chat       | Kafka and Go WebSockets                                          | Keep messages for a conversation together and deliver them to the people who have it open.                                 |
| Maps       | Geoapify, Leaflet and OpenStreetMap                              | Look up an address and show the exact spot alongside the directions.                                                       |
| Media      | Cloudinary and short-lived viewing links                         | Upload files straight from the browser and let the API check the result before it appears in the gallery.                  |
| Deployment | Docker, GitHub Actions, GitHub Container Registry and Render     | Build and deploy the web app, API and chat server separately.                                                              |

### How a chat message gets to you

Say you open the **Airport pickup** chat. How does your browser know which Go server will get the next message?

1. The browser asks Spring Boot for a WebSocket address. Spring hashes the event ID and chat ID together to find the chat's Kafka partition.
2. Spring asks Kafka which consumer owns that partition, then looks up its public address in MongoDB's `chat_servers` collection. Your browser opens a WebSocket to that server.
3. Someone types “We're at door 4.” Their browser sends an HTTP request to Spring, which publishes the message to the same partition.
4. The Go server reads it, sends it to the other people connected to that chat and saves it in MongoDB. If you open the chat after the pickup, you can still read it.

The local setup runs one Go server. The lookup gets interesting when there are two or three. A browser can have a perfectly good WebSocket connection and still hear nothing if another server is getting that chat's messages.

## Run it on your machine

You'll need Docker with Compose. The [Compose file](docker-compose.yml) starts the three apps plus MongoDB, Redis and Kafka.

```bash
git clone https://github.com/akhilreddy6g/Eventseasy.git
cd Eventseasy
cp .env.example .env.docker
```

Edit `.env.docker` before starting. Set `MEDIA_DELIVERY_TOKEN_TTL_SECONDS=300` and give `ACCESS_TOKEN_SECRET`, `REFRESH_TOKEN_SECRET`, `MEDIA_DELIVERY_TOKEN_SECRET` and `CRON_JOB_API_KEY` separate random values. You can generate each one with `openssl rand -hex 32`.

| To try                  | Set in `.env.docker`                                                                                                         |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Email invitations       | `MAIL` and `MAIL_PASS` for a Gmail account and its app password. Local development uses Gmail SMTP. Production uses Mailjet. |
| Address search          | `NEXT_PUBLIC_GEOAPIFY_API_KEY`. Leave it empty to use the OpenStreetMap tile fallback without Geoapify search.               |
| Photo and video uploads | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY` and `CLOUDINARY_API_SECRET` from your Cloudinary account.                      |

Restrict the Geoapify key to the sites where you run Eventseasy, including `http://localhost:3001` for development. The browser can read it. Keep the Cloudinary secret on the server. If you use `CLOUDINARY_URL`, remove the three individual Cloudinary placeholders first. Nonempty values take precedence over the URL.

Start everything from the repository root. The `--env-file` flag lets Compose read the same Kafka and map settings the API gets from `.env.docker`.

```bash
docker compose --env-file .env.docker up --build -d
docker compose --env-file .env.docker ps
```

Once MongoDB is ready, register the local chat server. You only need to do this once per database. The URL is the one your **browser** can reach.

```bash
docker compose --env-file .env.docker exec -T mongo mongosh Eventseasy --quiet --eval '
  db.chat_servers.updateOne(
    { csClientId: "chat-server-1" },
    { $set: { csApiUrl: "http://localhost:8080" } },
    { upsert: true }
  )
'
```

Open [localhost:3001](http://localhost:3001), sign up and host an event. The API runs on port `4000` and the chat server on `8080`.

<details>
<summary>Try it with two accounts</summary>

1. From the host account, add a destination and invite a second email address as a manager.
2. Open [localhost:3001](http://localhost:3001) in a private window. Sign up with that second address and join as a manager using the event ID from the email.
3. Add a landmark from the manager's account. Refresh the host's page and check that it shows up.
4. Start a chat and open it in both windows. Send a message from one, watch it appear in the other, then reload to check that it made it into the history.

</details>

<details>
<summary>Useful extras</summary>

**Follow the app logs**

```bash
docker compose --env-file .env.docker logs -f web backend chat-backend
```

**Run the API tests** inside the running container.

```bash
docker compose --env-file .env.docker exec backend ./mvnw test
```

You can also run the tests with JDK 17 from a fresh checkout. The Maven wrapper downloads the dependencies on the first run. The tests use mocks and saved examples, so you can leave the services stopped.

```bash
(cd backend && sh ./mvnw test)
```

**Stop the stack** and keep the MongoDB and Redis volumes.

```bash
docker compose --env-file .env.docker down
```

</details>

<details>
<summary>How deployments work on Render</summary>

On a push to `main`, the [publish workflow](.github/workflows/docker-publish.yml) checks which service directories changed. A change confined to `web/` builds just the web image. GitHub Actions publishes it to GitHub Container Registry for both AMD64 and ARM64, then the [deploy workflow](.github/workflows/deploy-render.yml) tells Render which image to pull using the commit SHA. That makes it possible to trace a deployment back to the exact code that built it.

The web build takes `NEXT_PUBLIC_API_URL` and `INTERNAL_API_URL` from GitHub Actions variables. Set runtime credentials for the API and chat server on their respective Render services. The local `.env.docker` stays on your machine.

**Address search needs one extra build argument.** The [web Dockerfile](web/Dockerfile) accepts `NEXT_PUBLIC_GEOAPIFY_API_KEY`, but the current publish workflow omits it. To enable autocomplete in a published image, pass that key at build time and rebuild the web image. Changing it on Render after the build won't change the JavaScript already sent to browsers.

</details>

## Decisions

**Your role belongs to the event.** I can host one event, help manage a second and attend a third. A single role on my account would get at least two of those wrong. Each invitation ties an email address to an event and a role. Joining checks all three.

**Keep the existing API when switching to Java.** Some routes returned results under `data` and others used `response`. MongoDB held document IDs as ObjectIds but references to them as strings. I kept both conventions so the web app could keep reading responses and the Go server could keep finding chats. The cost is that a new developer still has to know which shape each route uses. The [migration notes](backend/MIGRATION-NOTES.md) document the original behavior.

**Upload directly, stream through Spring.** Sending a 40 MB video through the API just to forward it to Cloudinary would move the same file twice. Instead, Spring signs the upload, the browser sends the file to Cloudinary and Spring verifies it before changing its status from `Uploading` to `Ready`. If you close the tab halfway through, the unfinished record can stay in MongoDB, but nobody sees a broken video in the gallery.

Viewing goes the other way. The browser gets a link for one file that expires after five minutes by default. Spring checks the link and streams the file from Cloudinary, forwarding requests for just part of the video so you can skip ahead. This works without Cloudinary's tokenized CDN feature. The trade-off is that playback uses bandwidth on the API server.

**Check permissions again when someone clicks Delete.** You can delete your own uploads. A manager can also delete files uploaded by someone who was a guest at the time, and a host can delete any file in the event. The API tells the page which checkboxes to show and checks the rule again when the request arrives. That matters if someone's access changes while the gallery is open.

## What I learned

- **Agreeing on SHA-256 was only the first step.** Both versions used SHA-256. They also had to agree on the exact string `eventId-chatId`, read the first four bytes as an unsigned number and take the remainder after dividing by the partition count. I kept [16 examples from Node](backend/src/test/resources/nest-partitions.json) so a change to any of those details would show up in the Java tests.
- **A real-time chat has two paths to debug.** When a message shows up after a refresh but never arrives live, I know to check which Go server owns the partition and which one the browser connected to.
- **A container has a different idea of localhost.** Next.js can reach Spring at `http://backend:4000` inside Compose. The browser on my laptop needs `http://localhost:4000`. That's why the web app has two API URLs.
- **A small edit can affect a lot of dashboards.** When a host takes down an event, clearing just the host's Redis entry leaves everyone else looking at an old list. The API clears the entry for each person who had access.

## Status and known limits

- **Invitations still have a placeholder link.** Open Eventseasy directly and use the ID in the email. In production, the API reports success as soon as it starts the Mailjet request, before it knows whether the email went through.
- **Uploads have limits.** Up to 10 files per request, 5 MB per image and 40 MB per video.
- **Taking down an event leaves files in storage.** The event disappears from dashboards, but its records stay in MongoDB and its files stay in Cloudinary. Leaving or being removed hides that member's uploads from the gallery. Deleting an individual gallery item explicitly asks Cloudinary to remove the file.
- **Live chat needs more work before I'd use it for sensitive conversations.** The Go server doesn't independently verify who's opening the WebSocket. It also broadcasts messages before saving them, so a failed database write can leave a message visible live but missing from history.

---

Built by Akhil Reddy Gaddam · [Portfolio](https://akhil-reddy-gaddam.onrender.com)
