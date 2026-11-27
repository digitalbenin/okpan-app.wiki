# Publish your work

## What does publishing mean?

When your objects, institutions and connections are ready, you can share them outside Ọkpan in two ways:

- **As a website** that anyone can browse and search. Ọkpan builds the website for you from your project. You don't need to know how to make websites.
- **As data**: a file with all your information, that others can reuse in spreadsheets, databases or other tools.

You find everything under *Publish* in the side menu:

- [The published website](The-published-website): what visitors see, page by page.
- [Website settings](#website-settings): the title, description, logo and content of the website.
- [Export website](#export-website): create the files of the website.
- [Put the website online](#put-the-website-online): publish those files on the internet, for example with GitHub Pages.
- [Export data](#export-data): save your data as a file.

---

## Website preview

At any time, click **Website preview** at the top of the screen to see how the website will look with your current data. Click **Data editor** to go back to your work. See [Data editor and Website preview](Basic-notions-and-navigation#data-editor-and-website-preview).

To see what the website contains, page by page, see [The published website](The-published-website).

---

## Website settings

**Website settings** controls how your project appears to visitors. Changes made here only affect the website, not Ọkpan itself.

![Website settings](images/publish-01-website-settings.png)

- **Website title**: the name of the website, up to 100 characters.
- **Short Description**: one or two sentences shown on the website, up to 300 characters.
- **About**: a longer text about the project: who made it, why, with which partners. You can use **bold**, *italics*, lists and links.
- **Logo**: drag an image here, or click **×** to remove the current one.

Fields marked **(en)** can be written in every language of the project. Use the language menu at the top right to switch. See [Add a language](Project-settings#add-a-language).

### Choose what to publish

At the bottom of Website settings, under **Filter objects**, you decide **which objects appear on the website**.

![Filter objects](images/publish-04-filter-objects.png)

- **Filter objects by status**: show **All** objects, only the **Completed** ones, or only the **Draft** ones. The number next to each tells you how many objects there are. For example, choose **Completed** to keep the objects you're still working on off the website. See [Draft and Completed](Objects#draft-and-completed).
- **Advanced filtering**: tick it to narrow down the objects further, for example by institution or by any other field.

At the bottom, Ọkpan tells you how many objects will be on the website, for example *213 objects will be shown on the website*. Click **Confirm** to save.

Which information is shown for each object depends on the **Visibility on website** setting of each field. See [Object fields](Object-fields).

<!-- TO CHECK: screenshot of Advanced filtering (shared with Export data?) -->

---

## Export website

**Export website** creates all the files of your website: pages, images and styles, in a single folder. You can then put this folder online.

![Export static website](images/publish-02-export-website.png)

The export includes:

- objects and institutions, with their information
- the project's media (images, videos, audio)
- connections, custom fields and the institutions' data
- the website settings: title, description, logo

Before exporting, choose:

- **Website interface language**: the language of the website's menus and buttons, for example *English*. The website can have only one interface language.
- **Hosting subdirectory** (optional): leave it empty if the website will be at the main address of a domain, for example `https://www.my-project.org`. If it will be in a sub-folder, write the name of the folder. For example, for GitHub Pages at `https://my-name.github.io/my-site`, write `/my-site`. See [Put the website online](#put-the-website-online).

Click **Export website** and choose where to save the folder.

> **Tip:** to open the exported website on your computer, it's best to put it online, or use the Website preview in Ọkpan. Opening the files directly from the folder may not work in every browser.

<!-- TO CHECK: confirm the export is a folder (not a .zip), and whether it can be opened locally by double-clicking index.html -->

---

## Put the website online

The exported folder is a **static website**: it's just files, with no database or special software needed to run it. That means you can put it online on many free or cheap services. Here are two simple options.

> Whichever service you choose, you'll need to **export the website again and upload it again** every time you want the online version to show your latest changes.

### Option 1: GitHub Pages (free)

#### What is GitHub?

[GitHub](https://github.com) is a website where people store and share files online, especially the files of software and websites. Files are kept in **repositories**: a repository is like a project folder online, which keeps the history of every change. A free account is enough.

**[GitHub Pages](https://pages.github.com)** is a free service of GitHub that turns a repository into a public website. You upload the files of your website to a repository, switch on GitHub Pages, and GitHub puts the website online for you.

To work with repositories from your computer, you can use **[GitHub Desktop](https://desktop.github.com)**, a free app that lets you upload and update files without typing commands.

The address of your website will be `https://your-username.github.io/your-repository-name`. So, **before exporting**, write `/your-repository-name` in the **Hosting subdirectory** field of [Export website](#export-website). For example, for a repository called `benin-collection`, write `/benin-collection`.

#### 1. Create a repository

1. Sign in to [github.com](https://github.com).
2. Click **+** at the top right, then **New repository**.
3. Give it a name, for example `benin-collection`. This becomes part of the website's address.
4. Choose **Public**. With a free account, GitHub Pages only works with public repositories.
5. Click **Create repository**.

#### 2. Upload the website files

**With GitHub Desktop (recommended):**

1. In GitHub Desktop, go to **File → Clone repository**, choose the new repository and a folder on your computer.
2. Copy **everything inside** the exported website folder into the cloned folder. The `index.html` file must be at the top level, not inside another folder.
3. In GitHub Desktop, write a short summary, for example *Publish website*, click **Commit to main**, then **Push origin**.

**From the browser:** on the repository page, click **uploading an existing file** (or **Add file → Upload files**), drag in the contents of the exported folder and click **Commit changes**. This works for small websites, but the browser accepts only a limited number of files at a time. If your project has many images, use GitHub Desktop instead.

#### 3. Switch on GitHub Pages

1. On the repository page, click **Settings**, then **Pages** in the menu on the left.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Under **Branch**, choose **main** and **/ (root)**, then click **Save**.

After a minute or two, the address of your website appears at the top of the same page. Open it to check that everything works.

#### Use your own domain (optional)

By default, the website's address is `https://your-username.github.io/your-repository-name`. If you own a domain name, for example `my-project.org`, you can use it instead. You buy domain names from a **domain registrar**, a company that sells and manages them.

1. **Export the website again with an empty Hosting subdirectory.** With your own domain, the website is at the main address, not in a sub-folder.
2. Upload the new files to the repository, replacing the old ones.
3. On the repository page, go to **Settings → Pages**. Under **Custom domain**, write your domain, for example `www.my-project.org`, and click **Save**.
4. Sign in to your domain registrar and open the **DNS settings** of your domain. Add the records GitHub needs:
   - for an address with **www** (for example `www.my-project.org`): a **CNAME** record for `www`, pointing to `your-username.github.io`
   - for the address **without www** (for example `my-project.org`): four **A** records pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`
5. Wait. DNS changes can take from a few minutes up to a day or two. When GitHub finds the records, a confirmation appears in **Settings → Pages**.
6. Tick **Enforce HTTPS**, so the website is served securely (with `https://`). The option becomes available a little while after the domain is confirmed.

Each registrar's DNS page looks a bit different. If you're unsure, search their help pages for "CNAME record" or "A record", or ask them for help. GitHub explains every case in detail in [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

> **Tip:** if you plan to use your own domain, set it up before sharing the website's address, so people don't get used to the GitHub one.

> **If the website looks broken** (no styles, or images missing):
> - Check that the **Hosting subdirectory** you used when exporting matches the repository name exactly, including the `/` at the start. With your own domain, it must be empty.
> - Add an empty file called `.nojekyll` at the top level of the repository. It tells GitHub to publish all the files as they are.

#### Update the website

Export the website again from Ọkpan, replace the files in the cloned folder with the new ones, then **Commit** and **Push origin** in GitHub Desktop. The online website updates after a minute or two.

### Option 2: Netlify Drop (free, no Git needed)

[Netlify Drop](https://app.netlify.com/drop) lets you publish a website by dragging a folder into your browser.

1. When exporting, leave **Hosting subdirectory** empty.
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop).
3. Drag the exported website folder onto the page.
4. Netlify gives you an address where the website is online. Create a free account to keep the website online and to update it later.

To update it, export again and drag the new folder onto your site's **Deploys** page in Netlify.

### Other services

Any service that hosts static websites works too, for example Cloudflare Pages, GitLab Pages or the web space of your institution. Upload the contents of the exported folder and set the **Hosting subdirectory** to match the address where the website will be.

> **Your own address:** most of these services let you use your own domain name, for example `www.my-project.org`, instead of theirs. Look for "custom domain" in their settings. In that case, leave **Hosting subdirectory** empty.

---

## Export data

**Export data** saves your project's data as a file, to keep a copy, share it, or use it in another tool.

![Export your data](images/publish-03-export-data.png)

### 1. Select the format

- **CSV**: best for spreadsheets, such as Excel or LibreOffice.
- **JSON**: best for developers and other software.
- **SQL**: a database file (SQLite), for database tools.

Tick **Include media in the export** to also export the images and other media files.

### 2. Filter objects

Choose which objects to export:

- **Filter objects by status**: **All**, only **Completed**, or only **Draft** objects. The number next to each tells you how many objects there are.
- **Advanced filtering**: tick it to narrow down the objects further, for example by institution or by field.

At the bottom, Ọkpan tells you how many objects the export will include, for example *Your export will include 213 objects*.

### 3. Export

Click **Export** and choose where to save the file.

<!-- TO CHECK: screenshot of Advanced filtering; what the export contains (one row per object? institution data, connections, custom fields?) -->

> **Export data or Export project?** **Export data** creates a file other tools can read. To save the whole Ọkpan project so you can open it again in Ọkpan, use [Export project](Project-settings#export-project) instead.

---

**Next step:** [Object fields](Object-fields)
