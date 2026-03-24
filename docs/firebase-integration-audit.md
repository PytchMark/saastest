# Firebase Integration Audit (VaultFlow / AI Studio export)

## 1) High-level architecture

- **Frontend:** React + Vite SPA with Firebase Web SDK (`firebase` npm package).
- **Backend server:** Express (`server.ts`) for Stripe checkout + serving SPA.
- **Firebase usage model:** All Firebase calls are made **directly from the browser client** using the Firebase Web SDK; there is no custom backend API proxying Firebase.
- **Services used:** Firebase Authentication, Cloud Firestore, Cloud Storage.

## 2) Where Firebase is configured

- `lib/firebase.ts` initializes app + services.
- It imports a static JSON file, `firebase-applet-config.json`, as Firebase config source.
- Firestore is initialized with an explicit named database id (`firestoreDatabaseId`) via `getFirestore(app, firebaseConfig.firestoreDatabaseId)`.

## 3) Exact Firebase config keys this app uses

From `firebase-applet-config.json`, this app expects:

- `projectId`
- `appId`
- `apiKey`
- `authDomain`
- `firestoreDatabaseId` *(custom/non-default DB id support)*
- `storageBucket`
- `messagingSenderId`
- `measurementId` *(present but empty in this export)*

> Note: `apiKey` in Firebase Web config is not a server secret by itself, but it should still be constrained in Google Cloud Console (HTTP referrer/app restrictions + API restrictions) as defense-in-depth.

## 4) Authentication flow (client-side)

- Auth state is observed globally via `onAuthStateChanged` in `lib/AuthContext.tsx`.
- Signup/signin in `components/AuthModal.tsx`:
  - `createUserWithEmailAndPassword(auth, email, password)`
  - `signInWithEmailAndPassword(auth, email, password)`
  - `signOut(auth)` for logout
- The app uses the authenticated user UID to scope all Firestore paths:
  - `users/{uid}` and subcollections.

## 5) Firestore access patterns

Primary collection model (per user):

- `users/{uid}` profile document
- `users/{uid}/folders/{folderId}`
- `users/{uid}/files/{fileId}`
- `users/{uid}/notes/{noteId}`
- `users/{uid}/teamMembers/{memberId}`

Realtime reads are done with `onSnapshot(...)` and `query(..., orderBy('createdAt', 'desc'))`.

Writes use:

- `addDoc(collection(...), {..., createdAt: serverTimestamp()})`
- `updateDoc(doc(...), ...)`
- `deleteDoc(doc(...))`

Firestore rules in `firestore.rules` enforce owner-only access (`request.auth.uid == uid`) and basic schema validation per collection.

## 6) Cloud Storage usage patterns

File uploads in `components/modals/FileModal.tsx`:

1. Generate pseudo-random file id segment.
2. Upload binary with resumable upload:
   - `uploadBytesResumable(ref(storage, storagePath), file)`
3. Get public download URL:
   - `getDownloadURL(uploadTask.snapshot.ref)`
4. Store metadata in Firestore (`users/{uid}/files`) including:
   - `storagePath`, `downloadURL`, `mimeType`, `size`, `folderId`, `createdAt`, etc.

File deletion in `pages/Dashboard.tsx`:

- Delete object in Storage first (`deleteObject(ref(storage, storagePath))`)
- Then delete Firestore document metadata.

Storage path convention in this app:

- `user_uploads/{uid}/{randomId}-{originalFileName}`

## 7) Endpoints in this app (non-Firebase)

This project only defines these Express routes in `server.ts`:

- `GET /api/health`
- `POST /api/create-checkout-session` (Stripe)

There are **no app-defined HTTP endpoints for Firebase**. Firebase SDK communicates directly to Firebase-managed endpoints under the hood.

## 8) Keys & env vars needed for Cloud Run deployment

### A) Required in current codebase

1. **`STRIPE_SECRET_KEY`** (server-side, required for `/api/create-checkout-session`).

### B) Required for Firebase in browser client

Current repo hardcodes Firebase web config in `firebase-applet-config.json`.

For production hardening on Cloud Run, prefer build-time env injection (e.g., `VITE_*`):

- `VITE_FIREBASE_API_KEY`
- `VITE_FIREBASE_AUTH_DOMAIN`
- `VITE_FIREBASE_PROJECT_ID`
- `VITE_FIREBASE_STORAGE_BUCKET`
- `VITE_FIREBASE_MESSAGING_SENDER_ID`
- `VITE_FIREBASE_APP_ID`
- `VITE_FIREBASE_MEASUREMENT_ID` (optional)
- `VITE_FIREBASE_FIRESTORE_DATABASE_ID` *(important for named DB parity with this app)*

Then map these into `initializeApp(...)` config in `lib/firebase.ts`.

### C) GCP/Firebase platform setup needed

- Enable Firebase Authentication provider(s) used (email/password in this app).
- Deploy Firestore rules (`firestore.rules`) aligned with your schema.
- Create Firestore indexes if needed for future compound queries.
- Configure Firebase Storage bucket + storage rules.
- Set authorized domains for Firebase Auth (Cloud Run service URL and custom domain).
- Restrict Firebase Web API key in Google Cloud Console.

## 9) If you want to rebuild similar SaaS apps consistently

Use this repeatable pattern:

1. **Client SDK init layer (`lib/firebase.ts`)**
   - one module exports `auth`, `db`, `storage`.
2. **Auth context (`lib/AuthContext.tsx`)**
   - global user session + loading + signOut.
3. **Domain model in Firestore**
   - root `users/{uid}` + user-scoped subcollections.
4. **Storage + metadata dual write**
   - upload bytes to Storage, then persist metadata in Firestore.
5. **Owner-scoped rules**
   - enforce UID ownership and shape validation.
6. **Env-driven config**
   - no hardcoded project ids in production branches.
7. **Cloud Run deploy discipline**
   - server secrets only in Cloud Run env/Secret Manager; web config provided at build-time.

## 10) Practical migration recommendations for this repo

- Replace `firebase-applet-config.json` with env-driven config.
- Add Storage security rules file (not currently in repo) mirroring owner-only logic by path.
- Add a bootstrap flow that creates `users/{uid}` profile document on first sign-in to match rules/data assumptions.
- Add validation in UI for file type/size limits before upload.
- Consider Cloud Functions for privileged workflows (e.g., quota enforcement, async media processing).

## 11) Security observations

- Firebase auth/data operations are client-side and rely on security rules (correct pattern for many SaaS apps).
- Firestore rules are present and fairly strict for data types/ownership.
- Firebase web config is currently committed as static JSON; acceptable technically, but env-based config + API key restrictions are strongly recommended.

## 12) Direct answer: can this pattern be reused for any SaaS app?

**Yes — with conditions.** You can reuse this as a baseline pattern for most CRUD/document SaaS apps on Firebase, **if** you keep all six pillars aligned:

1. **Auth model**
   - Your data paths must be scoped by `uid` (for example `users/{uid}/...`).
2. **Rules model**
   - Firestore + Storage rules must enforce the same ownership assumptions as your paths.
3. **Data model**
   - Your document schema, indexes, and query patterns must match your UI behavior.
4. **Upload model**
   - Store binary in Storage, then write metadata in Firestore (same as this app).
5. **Environment model**
   - Correct Firebase web config values at build/runtime, plus server secrets (Stripe, etc.).
6. **Operational model**
   - Authorized domains, key restrictions, and provider settings must be configured in Firebase/GCP.

If any one of these is misconfigured, the app will look “connected” but fail with permission errors, missing data, or broken uploads.

## 13) Minimal production-ready config template (recommended)

### `lib/firebase.ts` env-driven template

```ts
import { initializeApp } from 'firebase/app';
import { getAuth } from 'firebase/auth';
import { getFirestore } from 'firebase/firestore';
import { getStorage } from 'firebase/storage';

const firebaseConfig = {
  apiKey: import.meta.env.VITE_FIREBASE_API_KEY,
  authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN,
  projectId: import.meta.env.VITE_FIREBASE_PROJECT_ID,
  storageBucket: import.meta.env.VITE_FIREBASE_STORAGE_BUCKET,
  messagingSenderId: import.meta.env.VITE_FIREBASE_MESSAGING_SENDER_ID,
  appId: import.meta.env.VITE_FIREBASE_APP_ID,
  measurementId: import.meta.env.VITE_FIREBASE_MEASUREMENT_ID,
};

const firestoreDatabaseId =
  import.meta.env.VITE_FIREBASE_FIRESTORE_DATABASE_ID || '(default)';

const app = initializeApp(firebaseConfig);
export const auth = getAuth(app);
export const db = getFirestore(app, firestoreDatabaseId);
export const storage = getStorage(app);
```

### Required env vars for Cloud Run build/deploy

- `VITE_FIREBASE_API_KEY`
- `VITE_FIREBASE_AUTH_DOMAIN`
- `VITE_FIREBASE_PROJECT_ID`
- `VITE_FIREBASE_STORAGE_BUCKET`
- `VITE_FIREBASE_MESSAGING_SENDER_ID`
- `VITE_FIREBASE_APP_ID`
- `VITE_FIREBASE_MEASUREMENT_ID` (optional)
- `VITE_FIREBASE_FIRESTORE_DATABASE_ID` (required if using named DB like this app)
- `STRIPE_SECRET_KEY` (server-side only)

## 14) “Go-live” checklist for cloning this exact pattern

- [ ] Firebase project exists and web app is registered.
- [ ] Email/password auth enabled (or your required providers).
- [ ] Firestore database created (`(default)` or your named DB id).
- [ ] Firestore rules deployed and tested.
- [ ] Storage bucket created and Storage rules deployed.
- [ ] Authorized domains include your Cloud Run URL/custom domain.
- [ ] Web API key has referrer/API restrictions.
- [ ] Build pipeline injects all `VITE_FIREBASE_*` vars.
- [ ] Cloud Run service env has server secrets only (e.g., Stripe secret).
- [ ] End-to-end test: signup → upload file → view metadata → delete file.

## 15) Reusable “general prompt” to connect any app to Firebase

Use this with Codex/AI Studio/etc. and fill in placeholders:

```md
I want you to integrate Firebase into my app with production-ready patterns.

## App context
- Stack: <React/Vite|Next.js|Node|etc>
- Hosting target: <Cloud Run|Vercel|Firebase Hosting|etc>
- Auth providers: <email/password, Google, etc>
- Data domains: <users, orgs, projects, files, etc>
- Storage needs: <yes/no, upload limits, file types>
- Existing backend endpoints: <list>

## Requirements
1) Create/verify a single Firebase init module that exports:
   - auth
   - db (Firestore)
   - storage
2) Use env-based config (no hardcoded Firebase keys in source files).
3) Support named Firestore DB via env (fallback to `(default)`).
4) Implement auth state handling and route protection.
5) Implement user-scoped Firestore paths (uid-based ownership model).
6) Implement Storage upload flow + Firestore metadata write flow.
7) Add Firestore and Storage rules that enforce ownership and schema checks.
8) List all required env vars for local/dev/prod and for Cloud Run.
9) Keep server-only secrets out of frontend build output.
10) Add a short test plan that verifies signup/signin/read/write/upload/delete.

## Deliverables
- Code changes with clear file-by-file diffs.
- `.env.example` with required variables.
- Firestore rules and Storage rules files.
- A deployment checklist for Cloud Run.
- A “known failure points” section and how to debug each.

## Constraints
- Do not break existing app routes/components.
- Keep Firebase logic modular and reusable.
- Use TypeScript types where possible.
- Explain any assumptions before applying changes.
```

### Expected env variable baseline

- `VITE_FIREBASE_API_KEY`
- `VITE_FIREBASE_AUTH_DOMAIN`
- `VITE_FIREBASE_PROJECT_ID`
- `VITE_FIREBASE_STORAGE_BUCKET`
- `VITE_FIREBASE_MESSAGING_SENDER_ID`
- `VITE_FIREBASE_APP_ID`
- `VITE_FIREBASE_MEASUREMENT_ID` (optional)
- `VITE_FIREBASE_FIRESTORE_DATABASE_ID` (if using a named DB)
- Server-only secrets (example): `STRIPE_SECRET_KEY`
