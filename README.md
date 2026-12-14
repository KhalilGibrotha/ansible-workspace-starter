# Ansible Dev Spaces Quick Start

<!-- Edit this link once your repository exists: see "Point the Badge at
     Your Repository" in Getting Started. -->
[![Open in Dev Spaces](https://img.shields.io/badge/Open_in-Dev_Spaces-EE0000?logo=redhatopenshift&logoColor=white)](https://DEVSPACES-HOST/#https://GIT-SERVER/GROUP/REPOSITORY)

This repository is a quick start and introduction for teams new to writing
Ansible automation in OpenShift Dev Spaces. It gives you VS Code in a browser
tab with the Ansible tools already installed, plus a small example so you can
practice the write, check, run and test loop before you write your own
automation.

**Ansible in two sentences:** you describe the state a server should be in
(a package installed, a file in place, a service running) in YAML files
called playbooks, and Ansible connects to the servers and makes it so. Run it
twice and the second run changes nothing, because the server is already in
that state.

> **A quick start, not the full workspace.** This is a deliberately small
> setup on a public Ansible community image, meant to get a new team
> productive on day one. A fuller, internally built Ansible development
> workspace is planned (see [What May Come Later](#what-may-come-later)).
> Moving to it is expected to be a one-line change to `devfile.yaml`, so
> anything you build here carries over.

---

## Contacts and Support

| Role | Who | Contact |
|---|---|---|
| Owner of this quick start and guide | `<owner name>` | `<email or chat>` |
| Ansible developers (second contacts) | `<name>`, `<name>` | `<email or chat>` |
| Executive sponsor | `<sponsor name>` | |

### Who to Engage for What

Send every support request through `<intake process>`. It is routed to the
right team as shown below. `<executive sponsor>` is the escalation point.

| You need | Routed to |
|---|---|
| Ansible enablement or training, questions about writing Ansible, automation requirements, or getting content promoted to run on the automation platform | The Ansible team: `<Ansible team contact or channel>` |
| OpenShift or Dev Spaces problems (workspace will not start, image cannot be pulled, quotas, storage, Git access), or CI/CD pipeline needs | The OpenShift platform support team: `<platform support queue or channel>` |

**Problems with this guide or the quick start itself** (a step that is wrong or
unclear, a missing step, a broken link, a setting that does not work): tell
the owner above, with the section name and what you saw. For a fault in the
platform itself, use the platform support route instead.

---

## What This Workspace Is For

| In scope | Out of scope |
|---|---|
| Writing and testing Ansible playbooks, roles and collections | Building, running or debugging your application code |
| Lint, Molecule tests and dry runs inside the workspace | Running automation against shared, test or production servers (that happens as Automation Controller jobs) |
| Automation that **deploys** your application's build output | Compiling your application; your existing build pipeline keeps doing that |

**Keep Ansible code in its own repository**, separate from your application
code. Your application repository keeps its current tools (Visual Studio,
your build pipeline). The automation repository holds only Ansible content,
and its playbooks take a built release from wherever your pipeline publishes
it. The two repositories change at different speeds, have different
reviewers, and are tested in different ways; keeping them apart keeps each
pipeline simple.

**This workspace has no .NET SDK.** It is a Linux container built for
Ansible. Keep building your application where you build it today.

**Windows servers:** Ansible manages Windows over WinRM or PowerShell
Remoting, using the `ansible.windows` collection and a Python connection
library (`pywinrm` or `pypsrp`). Neither is in this image yet, and the
workspace usually has no network path to your servers. Start by writing and
linting Windows playbooks here. If your organization allows it, your
team's own development systems may be reached from the workspace with
development-only credentials; everything else runs as an Automation
Controller job.

---

## Words You Will See

| Term | Meaning |
|---|---|
| **Dev Spaces** | A service on OpenShift that runs your development environment in the cluster; you reach it from a browser |
| **Workspace** | Your personal development environment in Dev Spaces: a VS Code editor plus a Linux terminal |
| **Devfile** | `devfile.yaml`: tells Dev Spaces which image to run and which tasks to offer |
| **Image** | A packaged Linux filesystem with tools preinstalled; "pulling" an image means downloading it |
| **Namespace** | Your personal area in the OpenShift cluster, where your workspace runs |
| **Playbook** | A YAML file listing which servers to manage and what to do to them (`site.yml`) |
| **Task** | One step in a playbook, such as "install this package" |
| **Module** | The Ansible code a task calls, such as `ansible.builtin.copy` |
| **FQCN** | Fully qualified collection name: the full name of a module, `ansible.builtin.copy` rather than `copy` |
| **Role** | A reusable bundle of tasks and default values (`roles/example_role/`) |
| **Collection** | A published package of roles and modules, such as `ansible.windows` |
| **Private automation hub** | Your organization's server that collections are downloaded from. The only source this quick start uses; public Galaxy is turned off |
| **Idempotent** | Safe to run again: a second run reports `changed=0` because nothing needs changing |
| **Molecule** | The test tool for roles: applies a role, applies it again, then checks the result |
| **Execution environment** | A container image Automation Controller uses to run playbooks in production |
| **Automation Controller** | The Ansible Automation Platform service that runs approved playbooks against real servers |

---

## Getting Started

### Prerequisites

- The address of your Dev Spaces dashboard: `<dashboard URL>`.
- A Git repository for your team's automation, for example
  `<product>-automation`, created with a README so it is not empty (most Git
  servers offer an "initialize with a README" option). Who creates it:
  `<repo owner>`.
- The quick start zip: `<zip location>`. Save it to your laptop.
- Git access from Dev Spaces, set up once: see
  [Set Up Git Access](#set-up-git-access). Do this **before** you start your
  first workspace; a running workspace does not see a token added
  afterwards, and a private repository cannot be opened without it.
- Later, when you add collections: an account on your organization's private
  automation hub (`<automation hub URL>`). See
  [Install Collections from Automation Hub](#install-collections-from-automation-hub).

### Set Up Git Access

Dev Spaces clones and pushes with your Git credentials. If your
administrator has connected your Git server to Dev Spaces (OAuth), you are
asked to authorize on first use and can skip this section. Otherwise, create
a personal access token on your Git server with permission to read and write
repositories, then give it to Dev Spaces in **one** of these two ways. Both
store the token as a Secret in your own namespace, where only you and the
cluster administrators can read it.

**Method A: dashboard (recommended).**

1. In the Dev Spaces dashboard, open your user menu (top right) >
   **User Preferences** > **Personal Access Tokens** > **Add Personal Access
   Token**.
2. Choose your Git provider, enter the Git server's base address (for
   example `https://<git server>`), a name for the token, and the token
   itself.
3. Save. Start, or restart, your workspace afterwards.

**Method B: create the Secret yourself (the URL method).** Use this when the
dashboard page is missing or fails, or your Git server needs settings the
form does not offer.

1. Open `<dashboard URL>/api/user/id` in your browser. Copy the ID it shows.
2. Open `<dashboard URL>/api/kubernetes/namespace`. Copy the `name` value;
   this is your namespace.
3. Create this Secret in that namespace, either in the OpenShift web console
   (**+** (Import YAML) at the top of the console, with your namespace
   selected), or with `oc apply -f token.yaml -n <your namespace>` if you
   have the `oc` command and are logged in to the cluster:

   ```yaml
   apiVersion: v1
   kind: Secret
   metadata:
     name: personal-access-token-<provider>   # for example personal-access-token-github
     labels:
       app.kubernetes.io/component: scm-personal-access-token
       app.kubernetes.io/part-of: che.eclipse.org
     annotations:
       che.eclipse.org/che-userid: <ID from step 1>
       che.eclipse.org/scm-personal-access-token-name: <provider>   # github, gitlab, bitbucket-server or azure-devops
       che.eclipse.org/scm-url: https://<git server>
       # che.eclipse.org/scm-organization: <organization>   # Azure DevOps only
   type: Opaque
   stringData:
     token: <your token>
   ```

4. Start, or restart, your workspace. If you used a file, delete
   `token.yaml` afterwards; do not commit it.

> **Do not put the token in a Git URL** (`https://<token>@<git server>/...`).
> Git then stores it in plain text in `.git/config`, it shows up in shell
> history and in `git remote -v` output, and it is easy to commit or paste by
> accident. Use Method A or B.

### Bootstrap: Load the Quick Start into Your Repository

You open your new repository in Dev Spaces, add the quick start files to it
from inside the workspace, push them, and restart the workspace on the quick
start's tooling. No Git tools are needed on your laptop.

1. **Start a workspace from your repository.** In the dashboard, paste your
   repository's clone URL (the one ending in `.git`) into **Import from Git**
   and select **Create & Open**. Your repository has no `devfile.yaml` yet,
   so Dev Spaces starts it on its general-purpose default image. The Ansible
   tools are not there yet; that is expected.
2. **Upload the quick start zip.** In the Explorer panel, right-click an empty
   area under your repository's folder > **Upload...** and choose the zip
   from your laptop, or drag the zip from your desktop onto that folder.
3. **Unpack it into the repository.** Open a terminal (☰ > **Terminal** >
   **New Terminal**) and run, with your repository's folder name in place of
   `team-automation`:

   ```bash
   cd /projects/team-automation
   python3 -m zipfile -e ansible-devspaces-quick-start.zip .
   rm ansible-devspaces-quick-start.zip
   ls -a          # devfile.yaml, README.md and the dot files should be listed
   ```

   If the zip you downloaded has a different file name, use that name. The
   quick start's `README.md` replaces the one your Git server created; that is
   intended.

4. **Commit and push.**

   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "<your work email>"
   git add -A
   git commit -m "Add Ansible Dev Spaces quick start"
   git push
   ```

   If the push asks for a password or fails with an authentication error,
   your token is missing or was added after this workspace started: check
   [Set Up Git Access](#set-up-git-access), restart the workspace from the
   dashboard, and repeat the push.
5. **Check your Git server** shows the files, with `devfile.yaml` at the top
   level.
6. **Restart the workspace on the new devfile.** A normal restart keeps the
   old definition, so use the editor command instead: press **F1** (or
   **Ctrl+Shift+P**), type `Restart Workspace from Local Devfile`, and
   select **Dev Spaces: Restart Workspace from Local Devfile**. The
   workspace restarts on the Ansible tooling image; the first start
   downloads it and can take several minutes.

   If that command is not listed, or the restart fails: in the dashboard,
   open **Workspaces**, delete this workspace (your files are safe in Git),
   and follow [Start the Workspace](#start-the-workspace) to create a new one
   from your repository.
7. Point the badge at the top of this README at your repository, as the
   next section describes.
8. Continue with [Check the Tools](#check-the-tools).

### Point the Badge at Your Repository

The **Open in Dev Spaces** badge at the top of this README opens a workspace
from your repository in one click. It starts out pointing at placeholders.

1. Open `README.md` and find the badge link just under the title:

   ```text
   https://DEVSPACES-HOST/#https://GIT-SERVER/GROUP/REPOSITORY
   ```

2. Replace `https://DEVSPACES-HOST` with your Dev Spaces dashboard address
   (`<dashboard URL>`), and the part after `#` with your repository's
   address as your browser shows it, without `.git`. For example:

   ```text
   https://devspaces.example.com/#https://github.com/my-group/team-automation
   ```

   This opens your repository's default branch. To open another branch on
   GitHub, add `/tree/<branch>` to the repository address, for example
   `https://github.com/my-group/team-automation/tree/develop`.
3. Commit and push, then open the README on your Git server and select the
   badge. Dev Spaces opens your existing workspace for that repository if
   you have one; to force a new one, add `?new` to the end of the link.

### Alternative: Put the Quick Start in Your Repository from Your Laptop

If you already have Git on your laptop, you can do steps 2 to 5 there
instead:

1. Clone your new repository.
2. Copy the **contents** of the quick start zip into the repository root, so
   that `devfile.yaml` sits at the top level, not inside a subfolder.
   Dev Spaces only finds the devfile at the root. Include the hidden files
   (`.ansible-lint`, `.yamllint`, `.gitignore`, `.vscode/`).
3. Commit and push.

### Start the Workspace

Use this for every new workspace once the quick start is in your repository.

1. Open the Dev Spaces dashboard.
2. Paste your repository's clone URL (the one ending in `.git`) into
   **Import from Git** and select **Create & Open**.
3. Wait. The first start downloads the image and can take several minutes.
4. If VS Code asks whether you trust the authors of the files, choose
   **Yes**: it is your own repository, and the Ansible tools stay disabled
   otherwise.
5. Install the recommended **Ansible** extension if VS Code offers it. It
   brings its own dependencies (YAML and Python extensions); keep them.
6. Open a terminal: menu (☰) > **Terminal** > **New Terminal**.

### Check the Tools

```bash
ansible --version
ansible-lint --version
ansible-navigator --version
molecule --version
```

Each command prints a version. `ansible --version` also prints
`config file = /projects/<your repo>/ansible.cfg`, which confirms the
workspace is reading this repository's settings.

### First Run with Each Tool

Run these from the repository root. Each one is also a task under
**Terminal > Run Task > devfile**.

**ansible-lint** checks playbooks and roles for mistakes and bad practice.

```bash
yamllint --strict .
ansible-lint
```

Expect a last line of `Passed: 0 failure(s)` and `Profile 'production' was
required, and it passed`. "Production" is the name of the strictest rule set,
not a target: nothing is deployed. You may see a few deprecation warnings
above that line; they come from Ansible itself and are harmless. The same
findings appear in the editor's **Problems** panel as you type.

**ansible-navigator** runs playbooks and lets you browse the results and the
documentation.

```bash
ansible-navigator run site.yml --mode stdout   # plain output
ansible-navigator run site.yml                 # interactive: type :0 to open a play, Esc to go back, :q to quit
ansible-navigator doc ansible.builtin.copy     # module documentation
```

**molecule** tests a role.

```bash
molecule test
```

It runs these steps in order: cleanup, syntax check, **converge** (apply the
role; expect `changed=2`), **idempotence** (apply it again; it fails if
anything changes), **verify** (check the result), cleanup. Success ends
with:

```text
default > converge: Executed: Successful
default > idempotence: Executed: Successful
default > verify: Executed: Successful
...
default : actions=6  successful=6  disabled=0  skipped=0  missing=0  failed=0
```

The test runs against the workspace itself, so it needs no servers,
containers or extra permissions.

### Your First Role

Replace `my_role` below with your role's name: lowercase letters, digits and
underscores only.

1. Copy the example: `cp -r roles/example_role roles/my_role`
2. In `roles/my_role/defaults/main.yml` **and** `roles/my_role/tasks/main.yml`,
   rename every `example_role_` variable to `my_role_`. ansible-lint requires
   a role's variables to start with the role's name.
3. In `site.yml` and `molecule/default/converge.yml`, change
   `role: example_role` to `role: my_role`, and in `converge.yml` rename the
   `example_role_dest` variable too.
4. If you change what the role does, update `molecule/default/verify.yml`
   (what to check) and `molecule/default/cleanup.yml` (what to remove).
5. Update `roles/my_role/README.md`: what the role does, its variables, and
   its change risk.
6. Run `ansible-lint` and `molecule test` until both pass.
7. Commit and push from the **Source Control** panel or the terminal.

Before your first commit in a new workspace, set your Git identity again,
with your work email:

```bash
git config --global user.name "Your Name"
git config --global user.email "<your work email>"
```

This setting can be lost when the workspace restarts. To set it once for all
workspaces, use **User Preferences > Gitconfig** in the dashboard, if your
version has it.

### Install Collections from Automation Hub

Skip this until your content needs a collection beyond `ansible.builtin`.
Collections come only from your organization's private automation hub.
Public Galaxy is turned off in `ansible.cfg`, so a collection the hub does
not serve fails to install rather than arriving from the internet. If you
need one the hub lacks, ask the Ansible team (see
[Contacts and Support](#contacts-and-support)).

Steps 1 and 2 are once per repository. Steps 3 to 5 are once per person.

1. In `ansible.cfg`, replace `AUTOMATION-HUB-HOST` in the four `url =`
   lines with your hub's address, `<automation hub host>`. Commit and push.
   An address is not a secret; a token is.
2. Add the collections to `collections/requirements.yml`, each pinned to a
   version the hub serves. Search the hub's web UI to check. No `source:`
   lines.
3. Get a token. In the Ansible Automation Platform web UI, go to
   **Automation Content** > **API token** > **Load token**, and copy it.
   Loading a new token cancels your previous one, so anything else using
   the old one stops working.
4. Store the token as a Secret in your namespace, from a terminal in the
   workspace. Run the first line **by itself**: it waits for you to paste
   the token, and nothing shows while you paste. Then run the rest:

   ```bash
   read -rs -p "Automation hub token: " HUB_TOKEN; echo
   ```

   ```bash
   if [ -z "$HUB_TOKEN" ]; then
     echo "Token is empty: run the read line again by itself."
   else
     oc create secret generic automation-hub-token \
       --from-literal=ANSIBLE_GALAXY_SERVER_PUBLISHED_TOKEN="$HUB_TOKEN" \
       --from-literal=ANSIBLE_GALAXY_SERVER_RH_CERTIFIED_TOKEN="$HUB_TOKEN" \
       --from-literal=ANSIBLE_GALAXY_SERVER_VALIDATED_TOKEN="$HUB_TOKEN" \
       --from-literal=ANSIBLE_GALAXY_SERVER_COMMUNITY_TOKEN="$HUB_TOKEN"
     oc label secret automation-hub-token \
       controller.devfile.io/mount-to-devworkspace=true \
       controller.devfile.io/watch-secret=true
     oc annotate secret automation-hub-token controller.devfile.io/mount-as=env
   fi
   unset HUB_TOKEN
   ```

   The Secret's name is lower case; the four key names must stay exactly as
   shown, in upper case, because they become the environment variables
   `ansible-galaxy` reads. Check what you stored without showing the token:

   ```bash
   oc describe secret automation-hub-token
   ```

   Expect the two labels, the annotation, and four keys with a byte count
   each. Do not use `oc get secret ... -o yaml` on a shared screen: it shows
   the token (base64 is encoding, not protection).

   **No `oc` command in your workspace** (`oc: command not found`)? Create
   the same Secret in the OpenShift web console instead: select your
   namespace (its name is at `<dashboard URL>/api/kubernetes/namespace`),
   use **+** (Import YAML), and paste this with your token in all four places:

   ```yaml
   apiVersion: v1
   kind: Secret
   metadata:
     name: automation-hub-token
     labels:
       controller.devfile.io/mount-to-devworkspace: "true"
       controller.devfile.io/watch-secret: "true"
     annotations:
       controller.devfile.io/mount-as: env
   type: Opaque
   stringData:
     # One entry per hub repository in ansible.cfg. Same token in each.
     ANSIBLE_GALAXY_SERVER_PUBLISHED_TOKEN: <your token>
     ANSIBLE_GALAXY_SERVER_RH_CERTIFIED_TOKEN: <your token>
     ANSIBLE_GALAXY_SERVER_VALIDATED_TOKEN: <your token>
     ANSIBLE_GALAXY_SERVER_COMMUNITY_TOKEN: <your token>
   ```

5. Stop and start the workspace from the dashboard. A running workspace
   does not see a new Secret; a new terminal or a browser reload is not
   enough.
6. In a new terminal, check that the workspace sees the token and the hub,
   without printing the token:

   ```bash
   env | grep -c '^ANSIBLE_GALAXY_SERVER_.*_TOKEN='   # expect 4
   ansible-config dump --only-changed | grep -i galaxy | grep -vi token
   ```

   The second command lists your four hub servers and their URLs. Keep the
   `grep -vi token`: without it the output includes your token. Never run
   `ansible-config dump` unfiltered.
7. Run **Terminal > Run Task > devfile > Setup: install collections**. It
   checks the address and the token first and says what is missing. Then it
   installs into `collections/`, which Git ignores. To see each request when
   something fails, run the install by hand with `-vvv`:

   ```bash
   ansible-galaxy collection install -r collections/requirements.yml -p collections/ -vvv
   ```

To change the token later, load a new one (step 3), then:

```bash
read -rs -p "New automation hub token: " HUB_TOKEN; echo
```

```bash
if [ -z "$HUB_TOKEN" ]; then
  echo "Token is empty: run the read line again by itself."
else
  oc set data secret/automation-hub-token \
    ANSIBLE_GALAXY_SERVER_PUBLISHED_TOKEN="$HUB_TOKEN" \
    ANSIBLE_GALAXY_SERVER_RH_CERTIFIED_TOKEN="$HUB_TOKEN" \
    ANSIBLE_GALAXY_SERVER_VALIDATED_TOKEN="$HUB_TOKEN" \
    ANSIBLE_GALAXY_SERVER_COMMUNITY_TOKEN="$HUB_TOKEN"
fi
unset HUB_TOKEN
```

Then restart the workspace. Without `oc`, edit the Secret in the web
console (**Secrets** > `automation-hub-token` > **Edit Secret**).

### Other Secrets for Development Systems

Use the same pattern for any other value a playbook needs while you test,
such as a password for one of your team's development servers:

```bash
read -rs -p "Value: " DEV_VALUE; echo
```

```bash
oc create secret generic <team>-dev-<purpose> \
  --from-literal=<UPPER_CASE_VARIABLE_NAME>="$DEV_VALUE"
oc label secret <team>-dev-<purpose> \
  controller.devfile.io/mount-to-devworkspace=true \
  controller.devfile.io/watch-secret=true
oc annotate secret <team>-dev-<purpose> controller.devfile.io/mount-as=env
unset DEV_VALUE
```

Restart the workspace, then read the value in a playbook with
`lookup('ansible.builtin.env', 'UPPER_CASE_VARIABLE_NAME')`, and set
`no_log: true` on any task that uses it.

- **Development systems only.** Use credentials scoped to your team's
  development systems: an account that cannot log in to, or change, any
  shared, test or production server. Credentials for those live in
  Automation Controller and never come into a workspace.
- Prefer a dedicated development account over your own login.
- Key names become environment variables, so use upper case letters,
  digits and underscores.
- Never write the value into a file in the repository, including vars
  files and inventories.

---

## Credentials and Secrets

Never put passwords, tokens, keys or server credentials in this repository,
including in comments and examples. Credentials for shared, test and
production servers live in Automation Controller, which hands them to the
job at run time; they never come into a workspace. If your organization
allows development-system credentials in a workspace, store them the way it
documents (usually a Secret mounted into the workspace), never in a file. If a secret is committed by mistake,
tell the owner and `<security contact>` straight away; deleting the file does not remove
it from Git history.

---

## If Something Breaks

| Symptom | Likely cause | What to do |
|---|---|---|
| Workspace never starts; the dashboard shows `ImagePullBackOff` or `ErrImagePull` | The cluster cannot download the image named in `devfile.yaml` | Send the message to the OpenShift platform support team (see [Contacts and Support](#contacts-and-support)); they can tell you which image line your cluster can use |
| Workspace starts but the Ansible extension is missing or will not install | Your Dev Spaces instance's extension registry lacks it or one of its dependencies | Report it to the OpenShift platform support team (see [Contacts and Support](#contacts-and-support)); the terminal tools still work |
| Your files or Git settings are gone after a restart | The workspace is using temporary storage | Push your work often; ask the OpenShift platform support team (see [Contacts and Support](#contacts-and-support)) whether persistent storage is enabled |
| `ansible-lint` fails with a Galaxy or download error | Lint tried to download collections from the internet | `.ansible-lint` already sets `offline: true`; keep it |
| Install task says `No automation hub token in:`, or the token count is `0` | The Secret is missing; or it was created after this workspace started; or the key names are not exactly the upper-case `ANSIBLE_GALAXY_SERVER_..._TOKEN` names; or the label or annotation is missing | Run `oc describe secret automation-hub-token`: check the four key names, the two labels and the `mount-as: env` annotation. Fix what differs, then stop and start the workspace from the dashboard. See [Install Collections from Automation Hub](#install-collections-from-automation-hub) |
| Install fails with a redirect (3xx) or a login page | The hub treated the request as anonymous: usually a token missing for one of the four repositories | Check the count is 4 (see the same section); load a new token if needed |
| Install fails with `401` | The token was rejected: expired, replaced by a newer **Load token**, or `auth_url` was added to `ansible.cfg` | Load a new token, update all four values in the Secret, restart. Keep `auth_url` out |
| Install fails with `403` | Your hub account cannot read that repository | Ask the Ansible team for read access |
| Install fails with `404` or `not found` | Wrong address in `ansible.cfg`, or the hub does not serve that collection or version | Check the address; check the hub's web UI for the collection and version |
| Install fails with `CERTIFICATE_VERIFY_FAILED` | The workspace does not trust the hub's certificate authority | Send the message to the OpenShift platform support team; the Dev Spaces administrator imports the certificate authority for all workspaces. Do not turn off certificate checks |
| ansible-navigator errors about `podman` or pulling an image | Execution-environment mode was turned on | Keep `enabled: false` in `ansible-navigator.yml`, or add `--ee false` to the command |
| Molecule examples from the internet use the `podman` or `docker` driver and fail | Those drivers start containers inside the workspace, which this cluster may not allow | Use the included `default` scenario |
| The badge opens the wrong repository, or a 404 page | The badge link still has placeholders, or the repository address after `#` is wrong | Redo [Point the Badge at Your Repository](#point-the-badge-at-your-repository); copy the repository address from your browser's address bar |
| Workspace stopped by itself | Dev Spaces stops idle workspaces | Start it again from the dashboard |

### Why Execution-Environment Mode Is Off

ansible-navigator can run a playbook inside an execution environment, the
container image Automation Controller uses in production. In a workspace
that means a container inside a container, which only works where the
cluster allows it. With the mode off, navigator uses the Ansible already in
the workspace, which works everywhere. The execution-environment check
happens where the automation really runs: in Automation Controller.

---

## What May Come Later

Planned for an internally built workspace. None are available yet, and the
list may change.

- An internally built tooling image, mirrored inside the cluster, with the
  organization's certificate authorities, approved tool versions, and the
  Windows connection libraries.
- A guided task that stores and rotates the automation hub token from inside
  the workspace, with one copy of the token instead of four, and a deeper
  check of hub access.
- A status check at shell start that says what is missing and the next step.
- Molecule tests against a throwaway test container in your own namespace,
  closer to a real server than testing against the workspace.
- Execution environments maintained by the platform team, matching what
  Automation Controller runs.
- Commit and push checks (lint and secret scanning) and a reusable CI
  pipeline, so local results match the pull request.
- Scaffolding tasks for new roles and a library of how-to guides.

---

## References

- Red Hat: [Create and launch an Ansible development workspace](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.7/develop-assembly_workspaces_create_launch)
- Red Hat demo this quick start is modeled on: [ansible-devspaces-demo](https://github.com/redhat-developer-demos/ansible-devspaces-demo)
- [Ansible development tools documentation](https://ansible.readthedocs.io/projects/dev-tools/)
- [Managing Windows hosts with Ansible](https://docs.ansible.com/projects/ansible/latest/os_guide/intro_windows.html)
