# Host it privately

How to put a team page (a hub, a course, an onboarding site) on the web so only your own company accounts can open it. The original build runs three internal sites this way. With current free tiers and a domain you already own, it cost nothing at small-team size; check the providers' current terms. Claude does most of the work. A person does the clicks in each provider's dashboard.

Use this for anything built with `build/BUILD_YOUR_HUB.md` or `build/BUILD_YOUR_COURSE.md`. Read the whole page before you start. The checks at the end of Path A matter most.

## Pick a path

| Path | Good for | Refreshes on its own? | Needs |
|---|---|---|---|
| A. Repository, host, sign-in gate | A hub or course the whole team opens every day | Yes, from `tasks/reference-refresh.md` | A domain whose DNS you control, a GitHub account, and (our estimate) an hour or two once, longer if DNS is slow to move |
| B. A shared document | A small team, or no DNS access | Partly. The run updates a working copy; the owner copies changes to the published copy | Google Workspace or Microsoft 365 |
| C. A Claude artifact shared with your organization | Trying the idea for a few weeks | No. You ask the hub chat to update it | A Claude Team or Enterprise plan |

Start with C if you're unsure. Move to A once people open the page every day. On every path, owner-zone figures (pay, performance, owner money) never go on a hub.

## Path A, step by step

The original build uses GitHub, Netlify and Cloudflare. Any static host and any sign-in gate that checks a company account will do; the steps are the same in spirit. Until step 8 passes, keep only a placeholder page on the main branch. The guard and the search-blocking files go on main next to the placeholder (steps 6 and 7), so the checks test the real setup. The hub chat builds the real pages on a separate branch and merges them after the checks.

1. **A private repository.** Create one (for example `team-hub`) and keep it private. This is the page's source of truth. Every change is a commit someone can read and undo. Claude pushes to it; nobody edits the live site by hand or by drag-and-drop.
2. **A static host linked to the repository.** Create a site on the host from that repository, publishing the main branch. No build step is needed for plain HTML. The host deploys on its own from then on.
   - Turn off deploy previews and branch deploys. They publish copies at their own addresses.
3. **Move DNS to the gate's provider.** For Cloudflare on its free plan, the whole domain moves, not just a subdomain (subdomain-only setups need a paid plan). Before you switch nameservers, check that every existing record came across, above all your email records (MX, SPF, DKIM). Set SSL to "Full (strict)"; "Flexible" usually loops with a host that forces HTTPS.
4. **The sign-in gate.** The original build uses Cloudflare Access, free for small teams (the vendor says up to 50 users). In Cloudflare's Zero Trust dashboard, add a self-hosted application for your subdomain (for example `hub.yourcompany.com`):
   - Policy: allow emails ending in `@yourcompany.com`.
   - Sign-in: your company's Google or Microsoft login, or a one-time code by email.
   - Copy the application's audience (AUD) tag and your team domain (something like `yourteam.cloudflareaccess.com`). Step 6 needs both.
5. **Your own address.** Now add the subdomain to the host and create its DNS record in Cloudflare as DNS-only at first. Wait until the host shows a valid certificate for the subdomain, then switch the record to proxied. With "Full (strict)", proxying before the host has its certificate can give visitors an error page. Main holds only the placeholder, so nothing private is exposed while you wait.
6. **A host-side check.** See "Close the gaps around the gate" below. Commit it to main, next to the placeholder. Don't skip it.
7. **Keep it out of search.** Add to main a `_headers` file (or your host's equivalent) with `X-Robots-Tag: noindex` and a `robots.txt` that disallows everything.
8. **Check it from outside**, with the commands in "Checks". Only then merge the real pages to main.

### Close the gaps around the gate

Your sign-in gate sits in front of your own domain. Two kinds of request can go around it.

**The host's own addresses.** Hosts keep their own addresses alive alongside yours, and those skip the gate. On Netlify, for example:

- `yoursite.netlify.app`, the site's default address
- `main--yoursite.netlify.app`, the main branch's address
- `{deploy id}--yoursite.netlify.app`, one per deploy, kept for old deploys too

The original build found its main-branch address serving the full home page, figures included, weeks after launch. A redirect script in the page didn't help, because the HTML downloads before the script runs.

**Requests sent straight to the host.** Hosts route by the name a request asks for, and anyone can ask for your name while connecting to the host directly instead of through the gate. The gate never sees those requests.

The fix for both is a check on the host's side that runs before any page is sent. It answers only on your own address, and only when the request carries the gate's signed sign-in token. On Netlify that's an edge function in the repository, `netlify/edge-functions/guard.js`. This is a sketch: fill in your four values, have the hub chat deploy it, and run every check below before trusting it.

```
import { createRemoteJWKSet, jwtVerify } from "https://esm.sh/jose@5.9.6";

const SITE = "hub.yourcompany.com";
const COMPANY = "@yourcompany.com";
const TEAM = "https://yourteam.cloudflareaccess.com";
const AUD = "your-access-application-aud-tag";
const KEYS = createRemoteJWKSet(new URL(TEAM + "/cdn-cgi/access/certs"));

export default async (request, context) => {
  const url = new URL(request.url);
  if (url.hostname !== SITE) {
    return Response.redirect("https://" + SITE + url.pathname + url.search, 301);
  }
  const token = request.headers.get("cf-access-jwt-assertion");
  if (!token) return new Response("Forbidden", { status: 403 });
  try {
    const { payload } = await jwtVerify(token, KEYS, { issuer: TEAM, audience: AUD });
    if (!String(payload.email || "").toLowerCase().endsWith(COMPANY)) {
      return new Response("Forbidden", { status: 403 });
    }
  } catch {
    return new Response("Forbidden", { status: 403 });
  }
  return context.next();
};

export const config = { path: "/*" };
```

Other hosts and gates have their own way (a worker, a middleware file, host-level access rules, the gate's own connector). Whatever you use, it must check the gate's signed token, not just the address.

**Old deploys.** On Netlify, edge functions ship inside each deploy. Every deploy made before the guard keeps serving pages without it at its own address. After the guard is live, delete every older deploy in the host's deploy list, or move to a fresh site and delete the old one. Then check that an old deploy's address returns 404.

### Checks

A browser can be fooled by a redirect script. These can't. Run them from the hub chat or any terminal, signed out:

```
curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" https://hub.yourcompany.com/
curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" https://yoursite.netlify.app/
curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" https://main--yoursite.netlify.app/
curl -sk -o /dev/null -w "%{http_code}\n" --resolve hub.yourcompany.com:443:{host IP} https://hub.yourcompany.com/
```

- The first should redirect to the gate's sign-in page.
- The second and third should return 301 to your own address. Then follow the redirect and confirm it lands on the sign-in page, not the hub.
- The last connects straight to the host (find `{host IP}` by looking up `yoursite.netlify.app`) and should return 403. Some networks route through a proxy that ignores `--resolve`. If the result is the gate's redirect instead of 403, run it from another network. A result of 000 means the connection failed, not a pass: run it again.
- An old deploy's address (from the deploy list) should return 404.
- Then sign in with a company account and confirm the page loads, and with an outside account and confirm it doesn't.

Run them again after any change to hosting, DNS or the gate.

## Path B, a shared document

Keep the hub in a Google Doc or a Word file the refresh run edits, shared with the page's owner only. Readers get a separate published copy, shared with your company domain only, view-only, with link sharing off. The run puts held changes in a "Proposed changes" section at the top of the working copy, never in the published one (see `learn/12-publish-or-hold.md`). The owner copies approved changes across. Without a separate published copy, readers see unapproved changes, including customer copy, and act on them.

Before figures go on it: open the published copy's sharing settings and confirm it's company-only with link sharing off, then try it from an outside account.

## Path C, a Claude artifact

Ask the chat that builds the hub to publish it as an artifact, then open the artifact's Share menu and pick everyone in your organization. Only people signed in to your Claude organization can open it. Don't pick "Anyone with the link" if your organization allows it: that's public. (Anthropic's help center, "Share artifacts", read Dec 21, 2026.)

Updates happen when someone asks the hub chat for them. A scheduled refresh can't be counted on to republish an artifact, so this path has no automatic refresh. If people start relying on it daily, move to A.

Before figures go on it: confirm the share setting reads everyone in your organization, then open the link in a signed-out window and confirm it's refused.

## Sign-in for course tracking

A course's automatic tracking needs to know who is taking it. On Path A the gate already knows, and the guard above has checked the token. The safer way to pass that on is a second small edge function at a path like `/api/record`: it reads the verified email from the token and forwards the request to the tracking script with a shared secret that only the script and that function hold. Store the secret as an environment variable on the host, never in the repository. The gate's cookie stays HttpOnly, and no page script ever touches the token. `build/BUILD_YOUR_COURSE.md`, step 4, describes the rest. Keep third-party scripts off course pages.

## Things to plan for

- **Large files** (videos, big images) may be too big for a chat to push, and on most hosts every deploy replaces the whole file set, so files added by hand disappear. Keep them on a separate host that's also behind the gate, and link to them.
- **A chat may not have push access** to the repository. Give the hub chat and the refresh run access to that one repository, not to everything.
- **Who can see what.** Anyone your gate lets in can see every page. Decide what belongs there with that in mind. The hub follows the "never in a shared document" list in `learn/08-privacy-zones.md`, and it never carries customers' personal details.
