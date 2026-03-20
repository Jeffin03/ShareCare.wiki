<html><head></head><body><h1>ShareCare — Contributor Guide</h1>
<p>This guide is written for teammates joining the ShareCare project for Sprint 4. Read this fully before writing a single line of code.</p>
<hr>
<h2>1. What You're Building</h2>
<p>ShareCare is a web app for diabetes patients. It has two parts:</p>
<ol>
<li><strong>Medicine Request Portal</strong> — patients request medicine restocks from pharmacies, pharmacies manage and fulfil orders</li>
<li><strong>Community Feed</strong> — peer support platform for sharing recipes, exercises, snack ideas, and emotional support</li>
</ol>
<p>Sprints 1–3 are complete. Your job is <strong>Sprint 4 — the community feed</strong>.</p>
<p>The community feed pages already exist as static HTML with placeholder data. Your job is to wire them up to Firebase so they work with real data.</p>
<hr>
<h2>2. Initial Setup</h2>
<h3>Step 1 — Clone the repo</h3>
<pre><code class="language-bash">git clone https://github.com/Jeffin03/ShareCare.git
cd ShareCare
</code></pre>
<h3>Step 2 — Install dependencies</h3>
<pre><code class="language-bash">npm install
</code></pre>
<h3>Step 3 — Create your local env file</h3>
<p>Create a file at <code>js/env.js</code> (this file is gitignored — never commit it):</p>
<pre><code class="language-javascript">window.__env = {
  FIREBASE_API_KEY:             "get this from Jeffin",
  FIREBASE_AUTH_DOMAIN:         "sharecare-dev.firebaseapp.com",
  FIREBASE_PROJECT_ID:          "sharecare-dev",
  FIREBASE_MESSAGING_SENDER_ID: "get this from Jeffin",
  FIREBASE_APP_ID:              "get this from Jeffin"
};
</code></pre>
<p>Ask Jeffin for the actual values — he'll send you his <code>env.js</code>.</p>
<h3>Step 4 — Start a local server</h3>
<pre><code class="language-bash">npx serve .
</code></pre>
<p>Open <code>http://localhost:3000</code> in your browser.</p>
<h3>Step 5 — Run the tests to confirm everything is working</h3>
<pre><code class="language-bash">npm test
</code></pre>
<p>All tests should pass. If any fail, do not proceed — tell Jeffin.</p>
<hr>
<h2>3. Understanding the Codebase</h2>
<h3>Project structure</h3>
<pre><code>sharecare/
├── index.html                  ← Landing page
├── assets/style.css            ← Shared design system — DO NOT EDIT
├── auth/                       ← Login and signup pages
├── patient/                    ← Patient dashboard, new request, request detail
├── pharmacy/                   ← Pharmacy dashboard, order detail
├── community/                  ← Your pages: feed, post-detail, new-post
├── js/
│   ├── env.js                  ← Your local Firebase config (gitignored)
│   ├── firebase-config.js      ← Firebase initialisation — DO NOT EDIT
│   ├── auth.js                 ← Auth logic — DO NOT EDIT
│   ├── patient.js              ← Patient Firestore logic — reference this
│   ├── pharmacy.js             ← Pharmacy Firestore logic — reference this
│   └── community.js            ← YOUR FILE to write
├── scripts/seed.js             ← YOUR FILE to write
├── tests/
│   ├── auth.test.js            ← Reference for test pattern
│   ├── patient.test.js         ← Reference for test pattern
│   ├── pharmacy.test.js        ← Reference for test pattern
│   └── community.test.js       ← YOUR FILE to write
└── docs/
    ├── design-reference.md     ← Read before touching any HTML
    └── contributor-guide.md    ← This file
</code></pre>
<h3>Files you will edit</h3>
<ul>
<li><code>js/community.js</code> — write from scratch</li>
<li><code>community/feed.html</code> — wire to Firestore</li>
<li><code>community/post-detail.html</code> — wire to Firestore</li>
<li><code>community/new-post.html</code> — wire to Firestore</li>
<li><code>tests/community.test.js</code> — write from scratch</li>
<li><code>scripts/seed.js</code> — write from scratch</li>
<li><code>.github/workflows/deploy-prod.yml</code> — add seed step back</li>
</ul>
<h3>Files you must NOT edit</h3>
<ul>
<li><code>assets/style.css</code></li>
<li><code>js/firebase-config.js</code></li>
<li><code>js/auth.js</code></li>
<li><code>js/patient.js</code></li>
<li><code>js/pharmacy.js</code></li>
<li>Any patient or pharmacy HTML pages</li>
<li><code>package.json</code></li>
<li>Any workflow files except adding the seed step to <code>deploy-prod.yml</code></li>
</ul>
<hr>
<h2>4. How to Use Claude</h2>
<p>Claude is your coding assistant for this project. Before asking Claude to build or edit anything, always paste the contents of <code>docs/design-reference.md</code> as your first message. This gives Claude full context on the design system, color tokens, layout patterns, and rules.</p>
<p><strong>Good prompt example:</strong></p>
<pre><code>[paste entire design-reference.md here]

---

Now help me write js/community.js. It should have these functions:
getPosts, getPost, createPost, markHelpful, savePost, addComment, reportPost.
Follow the same pattern as js/patient.js which I'll paste below:

[paste js/patient.js here]
</code></pre>
<p><strong>Bad prompt example:</strong></p>
<pre><code>Write the community feed for a diabetes app
</code></pre>
<p>The more context you give Claude, the more consistent the output will be with the existing codebase.</p>
<hr>
<h2>5. Git Workflow</h2>
<h3>Never push directly to master</h3>
<p>All changes must go through a pull request. Jeffin will review and merge.</p>
<h3>Step 1 — Always start from latest master</h3>
<pre><code class="language-bash">git checkout master
git pull origin master
</code></pre>
<h3>Step 2 — Create a feature branch</h3>
<p>Use this naming pattern:</p>
<pre><code class="language-bash">git checkout -b feat/community-js
git checkout -b feat/community-feed
git checkout -b feat/community-post-detail
git checkout -b feat/community-new-post
git checkout -b feat/community-tests
git checkout -b feat/seed-script
</code></pre>
<p>One branch per task. Do not put multiple tasks in one branch.</p>
<h3>Step 3 — Make your changes</h3>
<p>Write the code, test it locally, run <code>npm test</code>.</p>
<h3>Step 4 — Commit your changes</h3>
<p>Write clear commit messages:</p>
<pre><code class="language-bash">git add .
git commit -m "feat: add community.js with getPosts, createPost, markHelpful"
</code></pre>
<p>Good commit message examples:</p>
<ul>
<li><code>feat: wire community feed with real-time Firestore listener</code></li>
<li><code>feat: add community.test.js with 20 unit tests</code></li>
<li><code>fix: resolve category filter not updating post list</code></li>
</ul>
<p>Bad commit message examples:</p>
<ul>
<li><code>update</code></li>
<li><code>changes</code></li>
<li><code>fix stuff</code></li>
</ul>
<h3>Step 5 — Push your branch</h3>
<pre><code class="language-bash">git push origin feat/community-js
</code></pre>
<h3>Step 6 — Open a Pull Request</h3>
<ul>
<li>Go to the GitHub repo</li>
<li>Click <strong>"Compare &amp; pull request"</strong></li>
<li>Title: same as your commit message</li>
<li>Description: what you built, what you tested, any notes for the reviewer</li>
<li>Assign Jeffin as reviewer</li>
<li>Link the task card from GitHub Projects</li>
</ul>
<h3>Step 7 — Address review comments</h3>
<p>If Jeffin leaves comments, fix them on the same branch, push again. The PR updates automatically.</p>
<h3>Step 8 — Wait for merge</h3>
<p>Do not merge your own PR. Jeffin will merge it once approved and tests pass.</p>
<hr>
<h2>6. Code Rules</h2>
<h3>Always load env.js before module scripts</h3>
<p>Every HTML page that uses Firebase must have this before the module script:</p>
<pre><code class="language-html">&lt;script src="../js/env.js"&gt;&lt;/script&gt;
&lt;script type="module"&gt;
  // your imports here
&lt;/script&gt;
</code></pre>
<h3>Always use requireAuth on protected pages</h3>
<pre><code class="language-javascript">import { requireAuth, logOut } from '../js/auth.js';
window.logOut = logOut;

requireAuth(async (profile) =&gt; {
  document.getElementById('userName').textContent = profile.name || 'User';
  // your page logic here
});
</code></pre>
<h3>Always use Firebase 10.12.0</h3>
<pre><code class="language-javascript">import { ... } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js";
import { ... } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-auth.js";
</code></pre>
<p>Never use any other version.</p>
<h3>Never hardcode colors</h3>
<p>Use CSS variables from <code>assets/style.css</code>. Never write <code>color: #4E8C75</code> — write <code>color: var(--primary)</code>.</p>
<h3>Always use logOut() for logout</h3>
<pre><code class="language-html">&lt;i class="ri-logout-box-r-line sc-logout" onclick="logOut()"&gt;&lt;/i&gt;
</code></pre>
<p>Never use <code>window.location.href = '../auth/login.html'</code> for logout.</p>
<h3>Always show the medical disclaimer on community pages</h3>
<pre><code class="language-html">&lt;div class="disclaimer"&gt;
  &lt;i class="ri-information-line"&gt;&lt;/i&gt;
  &lt;span&gt;This community shares personal experiences only — not medical advice. Always consult your doctor.&lt;/span&gt;
&lt;/div&gt;
</code></pre>
<hr>
<h2>7. Testing Rules</h2>
<p>Every JS module you write needs a test file. Follow the pattern in <code>tests/patient.test.js</code> exactly:</p>
<ol>
<li>Copy the pure logic functions from your JS file into the test file</li>
<li>Write <code>describe</code> blocks for each function</li>
<li>Write at least 3 tests per function</li>
<li>Run <code>npm test</code> before every commit — never commit with failing tests</li>
</ol>
<pre><code class="language-javascript">// Example pattern
function getCategoryLabel(category) {
  const labels = {
    recipes:  'Recipes',
    exercise: 'Exercise',
    // ...
  };
  return labels[category] || 'General';
}

describe('getCategoryLabel', () =&gt; {
  test('returns correct label for recipes', () =&gt; {
    expect(getCategoryLabel('recipes')).toBe('Recipes');
  });
  test('returns General for unknown category', () =&gt; {
    expect(getCategoryLabel('unknown')).toBe('General');
  });
});
</code></pre>
<hr>
<h2>8. Firestore Data Model Reference</h2>
<p>These are the collections already in Firestore. Your community pages will read from and write to <code>posts</code>, <code>comments</code>, <code>reports</code>, and <code>saved</code>:</p>
<pre><code>users/{uid}
  name, email, role, pharmacyId, createdAt

pharmacies/{id}
  name, address, area, phone, ownerId, createdAt

requests/{id}
  patientId, patientName, pharmacyId, pharmacyName,
  medicines[], status, preferredPickupTime, notes,
  pharmacyNotes, deliveryPreference, createdAt, updatedAt

posts/{id}
  authorId, authorName, title, body, category,
  tags[], helpfulCount, createdAt

comments/{id}
  postId, authorId, authorName, text, createdAt

reports/{id}
  postId, reportedBy, reason, createdAt

saved/{userId}/posts/{postId}
  savedAt
</code></pre>
<hr>
<h2>9. Community Categories</h2>
<p>Always use exactly these category values — spelling and case must match:</p>

Value | Display Label | Icon
-- | -- | --
recipes | Recipes | ri-restaurant-line
exercise | Exercise | ri-run-line
snacks | Snacks | ri-snack-line
support | Support | ri-heart-3-line
tips | Tips & Tricks | ri-lightbulb-line
ask | Ask Community | ri-question-answer-line


<hr>
<h2>10. Checklist Before Opening a PR</h2>
<ul>
<li>[ ] <code>npm test</code> passes with no failures</li>
<li>[ ] Tested the feature manually in the browser using <code>npx serve .</code></li>
<li>[ ] No <code>console.log</code> statements left in the code</li>
<li>[ ] No hardcoded colors — only CSS variables</li>
<li>[ ] Firebase version is <code>10.12.0</code> everywhere</li>
<li>[ ] <code>env.js</code> is NOT committed (check <code>git status</code>)</li>
<li>[ ] Medical disclaimer is shown on all community pages</li>
<li>[ ] Logout button uses <code>logOut()</code> not <code>href</code> redirect</li>
<li>[ ] Commit message is descriptive and follows the format</li>
<li>[ ] PR description explains what was built and how it was tested</li>
</ul>
<hr>
<h2>11. Getting Help</h2>
<p>If you're stuck:</p>
<ol>
<li>Check <code>docs/design-reference.md</code> first</li>
<li>Look at how similar logic is done in <code>js/patient.js</code> or <code>js/pharmacy.js</code></li>
<li>Look at how similar pages are wired in <code>patient/dashboard.html</code></li>
<li>Ask Claude — paste the design reference and relevant existing files for context</li>
<li>If still stuck, message Jeffin</li>
</ol>
<hr>
<p><em>Last updated: Sprint 3 complete</em></p></body></html>