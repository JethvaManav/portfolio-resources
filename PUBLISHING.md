# Publishing and maintaining the resource repository

## One-time setup (GitHub Desktop on Windows)

1. Extract this starter in a temporary folder. In GitHub Desktop use File > New repository.
2. Name it `portfolio-resources`. Set Local path to a permanent parent directory such as `D:/Projects`. Select Create repository. Choose a separate directory from your existing manav-portfolio website repository.
3. Copy the CONTENTS of the extracted portfolio-resources folder into the new local repository. Include .gitignore and the Markdown files/folders, but keep the new repository's hidden .git folder intact.
4. Review the files in GitHub Desktop. Commit to main (suggested summary: Set up portfolio resource folders).
5. Choose Publish repository. Select your own account and the name portfolio-resources. Set it public ONLY if all committed files are intended for public sharing. For a public website that links to these files, visitors must be able to access them.
6. Check the new GitHub repository in your browser. The README files keep the otherwise empty directories visible in Git.

## Add material

1. Copy your approved file into the matching folder from RESOURCE-CATALOG.md.
2. Use descriptive lowercase hyphenated filenames, e.g. `market-structure-notes.pdf`.
3. If a file is a revised version of the same resource, consider keeping the same path so its main-branch website link remains valid. Changes to a public file become visible through that link after you push them.
4. Review the changed files, make a descriptive commit, then push. Confirm the file opens in GitHub while signed out (or in a private browser window).
5. Open the INDIVIDUAL file on GitHub and copy its browser URL or Raw URL. Example only:

   `https://github.com/YOUR_USERNAME/portfolio-resources/blob/main/knowledge/market-structure/market-structure-notes.pdf`

6. Open the website project’s local editor.html. Choose Knowledge, Books or Coding Projects, expand the corresponding entry and add an attachment. Provide its name, file type and URL.
7. Choose File access for an authorized downloadable file. Choose Authorized reference for a publisher/author or official source webpage. For a Pine Script file, choose Pine Script to enable source preview and copy. Confirm permission and publish the attachment; export content.js, replace it in the WEBSITE repository and commit/push that repository too. For public strategy reports, use the existing backtest chart or report link field.
8. Repeat as needed. No need to copy these files to the website repository as well.

## Maintenance and cautions

- Keep the resource repository separate from the website repo. Private broker data, secrets, original restricted files, and unpublished proprietary code should remain outside the public repository.
- A public file is accessible even if you never link it on your site. Removing a file in a later commit does not necessarily remove it from Git history.
- For books without redistribution permission, keep the PDF private and use authorized links instead.
- Ordinary GitHub repositories block individual files larger than 100 MiB; use an appropriate authorized hosting solution for larger materials. Git LFS may not work with the website's raw-file preview. Prefer small files and stable filenames.
- This starter is not an initialized or published GitHub repo. Create and publish it yourself as described above. Contents are placeholders, not fabricated results or actual resources.

GitHub Desktop documentation: https://docs.github.com/en/desktop/overview/creating-your-first-repository-using-github-desktop
GitHub large-file documentation: https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github
