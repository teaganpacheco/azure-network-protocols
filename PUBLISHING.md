# Publishing the Project to GitHub

The package is designed for the repository:

```text
https://github.com/teaganpacheco/azure-network-protocols
```

## Before Publishing

1. Confirm the repository exists under the `teaganpacheco` account.
2. Confirm the repository name is exactly `azure-network-protocols`.
3. Confirm its visibility is **Public** if it should be accessible from the profile README.
4. Review every screenshot using `SECURITY.md` and `evidence/README.md`.
5. Decide which license, if any, should govern reuse of the educational content.

> [!NOTE]
> Without a license, normal copyright restrictions apply. Select a license deliberately rather than copying one into the project automatically.

## Option 1: Upload Through the GitHub Website

Use this approach when the repository is empty or contains only a placeholder README.

1. Extract the project ZIP locally.
2. Open the `azure-network-protocols` repository.
3. Select **Add file** > **Upload files**.
4. Drag the project contents into the upload area.
5. Confirm that `README.md`, not the outer folder itself, is at the repository root.
6. Enter a commit message such as:

   ```text
   Build Azure NSG and network protocol lab documentation
   ```

7. Commit directly to `main`, or create a branch and pull request.

## Option 2: Publish with GitHub Desktop

1. Clone the existing repository in GitHub Desktop.
2. Open its local folder.
3. Copy the contents of this package into the cloned repository.
4. Return to GitHub Desktop and review the changed files.
5. Use the summary:

   ```text
   Build Azure networking lab project
   ```

6. Add the description:

   ```text
   Convert the CourseCareers Azure lab into a portfolio-ready GitHub project with student instructions, workshop guidance, troubleshooting, knowledge checks, and evidence standards.
   ```

7. Select **Commit to main**.
8. Select **Push origin**.

## Option 3: Publish with Git

From the extracted package directory:

```bash
git init
git branch -M main
git remote add origin https://github.com/teaganpacheco/azure-network-protocols.git
git add .
git commit -m "Build Azure networking lab project"
git push -u origin main
```

If the remote repository already contains commits, clone it first instead of initializing a separate history:

```bash
git clone https://github.com/teaganpacheco/azure-network-protocols.git
cd azure-network-protocols
# Copy the package contents into this directory.
git add .
git commit -m "Build Azure networking lab project"
git push origin main
```

## Confirm the Profile Link

The profile repository should contain a Markdown link similar to:

```markdown
- [Network Security Groups (NSGs) and Inspecting Network Protocols](https://github.com/teaganpacheco/azure-network-protocols)
```

After publishing:

1. Open the link in a private/incognito browser window.
2. Confirm the repository is accessible without signing in.
3. Confirm the root README renders.
4. Test all internal document links.
5. Verify the Mermaid architecture diagram renders.
6. Confirm no sensitive information is visible.

## Suggested Repository Metadata

**Description**

```text
Hands-on Azure lab for configuring Network Security Groups and inspecting ICMP, SSH, DHCP, DNS, and RDP traffic with Wireshark.
```

**Topics**

```text
azure
cloud-security
network-security
network-security-groups
wireshark
icmp
ssh
dhcp
dns
rdp
windows
ubuntu
cybersecurity-lab
coursecareers
```

## Suggested Initial Commits

A clean history could use:

1. `Add Azure networking lab documentation`
2. `Add sanitized protocol capture evidence`
3. `Add Haiku workshop outline and knowledge check`

## Final Repository Review

- [ ] Root `README.md` renders correctly.
- [ ] Internal links open the correct files.
- [ ] Repository visibility matches your intent.
- [ ] Profile README link opens publicly.
- [ ] Images are sanitized and readable.
- [ ] No `.pcap`, `.rdp`, key, secret, or `.env` file is tracked.
- [ ] Lab cleanup is prominently documented.
- [ ] Repository description and topics are set.
