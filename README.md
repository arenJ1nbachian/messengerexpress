# MessengerExpress

A personal messaging project built with React, Express, Socket.IO and MongoDB. Users can send message requests, see who's online and get live updates when someone starts typing.

## What happens when you close a tab?

A user may have two tabs open. Closing one tab ends a connection, but the person is still online in the other tab.

The [server](backend/app.js) tracks a set of socket IDs for each user. When a tab disconnects, it removes that socket ID. Only after the last connection closes does it schedule an offline notification. The delay gives the browser time to reconnect during a page refresh.

## How a message moves through the app

1. The [chat box](src/Layout/ChatBox.jsx) sends the message to the Express API.
2. The [conversation controller](backend/controllers/convo-controller.js) saves the message in MongoDB and updates the conversation.
3. Socket.IO sends an event to the recipient's connected tabs. The [React event handlers](src/hooks/useSocketEvents.js) update the conversation list or incoming requests.

## Run locally

You'll need Node.js, npm and a running MongoDB instance. Start both terminals in the repository root.

**1. Configure the two apps**

Create `backend/.env` with a local development database and a private, randomly generated signing secret.

```dotenv
MONGO_URI=mongodb://127.0.0.1:27017/messengerexpress_dev
JWT_SECRET=replace_with_a_random_secret
FRONT_END=http://localhost:3000
PORT=5000
```

Create a second `.env` in the repository root for React.

```dotenv
REACT_APP_API_BASE=http://localhost:5000
```

Keep secrets in the backend only. React settings are visible in the browser.

**2. Start the API in the first terminal**

```sh
cd backend
npm install
npm start
```

**3. Start React in the second terminal**

```sh
npm install
npm start
```

Open [localhost:3000](http://localhost:3000). Restart the relevant server after changing its environment file.

## Try it with two people

Use separate browser profiles and create two test accounts. Send a request from one account and accept it from the other. Start typing in one window and watch the other for the typing indicator. Then open a second tab for the same account and close just one tab to check how the online status behaves.

## Backend checks

Run `npm test` from `backend/` to start Jest. The [existing tests](backend/tests/user-controller-tests) focus on user accounts, including login and registration. They use an in-memory MongoDB instance, which may download a MongoDB binary on the first run. The two-browser exercise above checks the live events manually.
