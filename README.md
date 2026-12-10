# UniVibe

**Live: [univibe-nu.vercel.app](https://univibe-nu.vercel.app)**

Every university has the same problem: events happen, and half the students find out the day after. UniVibe is one campus feed where any student can post an event and others can join it, react to it, share it and get a push notification before it starts.

React 19 + Vite on the front, Supabase (Postgres, Auth, row-level security) on the back, with OneSignal web push.

## What's interesting inside

- **No Supabase SDK.** The client talks to Supabase's REST and Auth endpoints with plain `fetch`: sign-up, sign-in, session refresh and PostgREST queries such as `event_reactions?event_id=eq.…`. That kept the bundle small and made every request visible while I learned how PostgREST and RLS actually behave.
- **One reaction per person, enforced in the flow.** Choosing 🔥 removes your 👀 first. Tapping the same emoji again removes it. The reaction counts on the card update optimistically.
- **Live countdowns** on every card (a `useCountdown` hook), and a "Trending on campus" row ranked by how many people joined.
- **Public and private events.** Public events are join-and-go, with a capacity bar that blocks joining when full. Private events turn "join" into a request that the host approves, so the button moves through *request → pending → approved*.
- **Push notifications** use OneSignal's soft prompt first and fall back to the browser's native permission prompt when OneSignal isn't loaded, so users never see a raw browser popup without context.
- **Share links** go straight to an event.

## Run

```bash
npm install
cp .env.example .env      # VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY
npm run dev
```

Only the public anon key belongs in a Vite app. All protection comes from row-level security policies on the tables (`users`, `events`, `event_attendees`, `event_reactions`, `event_reminders`).
