# Debug Battle 6 — Bugs Solved

## Bug 1 — `jwt.js` env key typo
- **Where:** `server/src/utils/jwt.js:22`
- **Why:** The code read `env.JWT_ACCES_SECRET` but the env variable is `JWT_ACCESS_SECRET`, so the secret was `undefined` and every token verification threw an error, breaking all authenticated routes.
- **What:** Changed `env.JWT_ACCES_SECRET` to `env.JWT_ACCESS_SECRET`.

## Bug 2 — signup username-exists check inverted
- **Where:** `server/src/services/auth.service.js:17`
- **Why:** `if (!exists)` threw a 409 when the username was free and allowed duplicates when taken.
- **What:** Removed the `!` so it throws only when the username is already taken (`if (exists)`).

## Bug 3 — login password check inverted
- **Where:** `server/src/services/auth.service.js:40`
- **Why:** `if (isPasswordValid)` rejected correct passwords and accepted wrong ones.
- **What:** Added `!` so it rejects only invalid passwords (`if (!isPasswordValid)`).

## Bug 4 — invitePlayer unconditional throw (dead code)
- **Where:** `server/src/services/gameInvite.service.js:40`
- **Why:** `throw` fired unconditionally after computing `isReceiverOnline`, so all code below was unreachable and invites could never be sent.
- **What:** Wrapped the throw inside `if (!isReceiverOnline)`.

## Bug 5 — respondToInvite wrong status check
- **Where:** `server/src/services/gameInvite.service.js:64`
- **Why:** New invites have status `pending` but the check required `accepted`, so every response attempt threw 404.
- **What:** Changed the check from `!== 'accepted'` to `!== 'pending'`.

## Bug 6 — getFriendsList hardcoded online: false
- **Where:** `server/src/services/friendship.service.js:108`
- **Why:** `isOnline` was computed but the return hardcoded `online: false`, so every friend always looked offline.
- **What:** Changed `online: false` to `online: isOnline`.

## Bug 7 — GameManager only increments X score
- **Where:** `server/src/services/game/GameManager.js:98`
- **Why:** `game.scores.X += 1` ran regardless of winner, so Player O could never win a match.
- **What:** Changed to `game.scores[winResult.winner] += 1`.

## Bug 8 — GameManager never toggles isXTurn
- **Where:** `server/src/services/game/GameManager.js:134`
- **Why:** The `else` block was empty, so turns never alternated and the same player kept moving.
- **What:** Added `game.isXTurn = !game.isXTurn` in the else block.

## Bug 9 — clearCredentials wrong localStorage key
- **Where:** `client/src/store/authSlice.js:51`
- **Why:** Token was stored as `accessToken` but logout removed `token`, so the token persisted and the app stayed "logged in".
- **What:** Changed `localStorage.removeItem('token')` to `localStorage.removeItem('accessToken')`.

## Bug 10 — LandingPage wrong route
- **Where:** `client/src/pages/LandingPage.jsx:12`
- **Why:** Navigated to `/auth/signup` which is not a registered route, causing a redirect loop.
- **What:** Changed to `navigate('/signup')`.

## Bug 11 — useSignup selectAvatar wipes form data
- **Where:** `client/src/features/auth/hooks/useSignup.js:75`
- **Why:** `setFormData(() => ({ avatar }))` replaced the whole state, discarding username/password/fullName entered in earlier steps.
- **What:** Changed to `setFormData((prev) => ({ ...prev, avatar: avatar.url }))` to merge.

## Bug 12 — OnlineGame score props swapped
- **Where:** `client/src/features/game/components/OnlineGame.jsx:203-204`
- **Why:** `XScore` was fed O's score and `OScore` was fed X's score, so the scoreboard was reversed.
- **What:** Swapped to `XScore={match.scores?.X ?? 0}` and `OScore={match.scores?.O ?? 0}`.

## Bug 13 — OnlineGame final winner label inverted
- **Where:** `client/src/features/game/components/OnlineGame.jsx:234`
- **Why:** `!==` showed "YOU" when the player actually lost.
- **What:** Changed `!==` to `===`.

## Bug 14 — GameProvider optimistic update wrong mark
- **Where:** `client/src/features/game/providers/GameProvider.jsx:57`
- **Why:** `prev.isXTurn ? 'O' : 'X'` placed the opponent's mark on the player's turn, causing a visible flicker.
- **What:** Changed to `prev.isXTurn ? 'X' : 'O'`.

## Bug 15 — GameProvider optimistic update doesn't toggle turn
- **Where:** `client/src/features/game/providers/GameProvider.jsx:61`
- **Why:** `isXTurn: prev.isXTurn` left the turn unchanged so the UI kept saying "Your Turn".
- **What:** Changed to `isXTurn: !prev.isXTurn`.

## Bug 16 — db.js hardcoded URI ignored .env
- **Where:** `server/src/config/db.js:14-15`
- **Why:** The MongoDB URI was hardcoded to a different Atlas cluster/database than the one in `.env`, so changing `MONGODB_URI` in `.env` did nothing and every URI the user tried was ignored.
- **What:** Replaced the hardcoded string with `env.MONGODB_URI`.

## Bug 17 — GameHeader invite toast Accept/Decline swapped
- **Where:** `client/src/features/game/components/GameHeader.jsx:436-453`
- **Why:** The "Decline" button called `accept` and the "Accept" button called `reject`, so clicking the labels did the opposite action.
- **What:** Swapped the action strings so each button performs its labeled action.

## Bug 18 — GameHeader online indicator colors inverted
- **Where:** `client/src/features/game/components/GameHeader.jsx:52-56`
- **Why:** Green dot showed when the friend was offline and gray when online.
- **What:** Swapped the class names so green = online, gray = offline.

## Bug 19 — GameHero title overlaps and blocks buttons
- **Where:** `client/src/features/game/components/GameHero.jsx:359`
- **Why:** The decorative "TIC TAC TOE" title had `z-20` and `translate-y-[40%]`, overlapping the "In Person" / "Online with Friend" buttons which had `z-10`, so clicks and hover were blocked by the title.
- **What:** Added `pointer-events-none` to the title and bumped the blue section content from `z-10` to `z-30`.

## Bug 20 — Sent friend request not shown in friends panel
- **Where:** `client/src/features/game/components/GameHeader.jsx:405, 179, 427`
- **Why:** `fetchFriendshipData` was not memoized, so the poll/refresh ran with a stale closure and the sent request only appeared if the async re-fetch happened to win the race; without an immediate update the request looked like it vanished from the panel.
- **What:** Wrapped `fetchFriendshipData` in `useCallback`, added it to the polling effect deps, and added an optimistic insert into `sentRequests` right after a successful `sendRequest` so the request shows instantly.
