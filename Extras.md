<h1 align="center">Features</h1>

### a) Bot Commands

- Set these commands in [@BotFather](https://t.me/BotFather)
  
  ```
  mirror - Mirror
  zipmirror - Mirror and upload as zip
  unzipmirror - Mirror and extract files
  qbmirror - Mirror torrent using qBittorrent
  qbzipmirror - Mirror torrent and upload as zip using qb
  qbunzipmirror - Mirror torrent and extract files using qb
  leech - Leech
  zipleech - Leech and upload as zip
  unzipleech - Leech and extract files
  qbleech - Leech torrent using qBittorrent
  qbzipleech - Leech torrent and upload as zip using qb
  qbunzipleech - Leech torrent and extract using qb
  clone - Copy file/folder to Drive
  count - Count file/folder of Drive
  watch - Mirror yt-dlp supported link
  zipwatch - Mirror yt-dlp supported link as zip
  leechwatch - Leech through yt-dlp supported link
  leechzipwatch - Leech yt-dlp support link as zip
  leechset - Leech settings
  setthumb - Set thumbnail
  status - Get Mirror Status message
  rsslist - List all subscribed rss feed info
  rssget - Get specific No. of links from specific rss feed
  rsssub - Subscribe new rss feed
  rssunsub - Unsubscribe rss feed by title
  rssunsuball - Remove all rss feed subscriptions
  list - Search files in Drive
  search - Search for torrents with API
  cancel - Cancel a task
  cancelall - Cancel all tasks
  del - Delete file/folder from Drive
  log - Get the Bot Log
  shell - Run commands in Shell
  restart - Restart the Bot
  stats - Bot Usage Stats
  ping - Ping the Bot
  help - All cmds with description
  ```

---

### b) Using Service Accounts (SA)

> **<u>NOTE</u>**: Generating/Downloading SA is already included in Helper Script, this is just some extra info and some more commands.

> **NOTE**: Using Service Accounts is only recommended while uploading to a Team Drive.

> **WARNING**: Abuse of this feature is not the aim of this project and we do **NOT** recommend that you make a lot of projects, just one project and 100 SAs allow you plenty of use, its also possible that over abuse might get your projects banned by Google.
> 
> 1 Service Account can upload/copy around 750 GB a day, 1 project can make 100 Service Accounts so you can upload 75 TB a day or clone 2 TB from each file creator (uploader email).

- If you have created SAs in past from this script, you can redownload the keys by running:
  
  ```
  python3 gen_sa_accounts.py --download-keys project_id
  ```

- List your projects ids
  
  ```
  python3 gen_sa_accounts.py --list-projects
  ```

- Enable services automatically by this command
  
  ```
  python3 gen_sa_accounts.py --enable-services <PROJECTID>
  ```

- Create Service Accounts to current project
  
  ```
  python3 gen_sa_accounts.py --create-sas <PROJECTID>
  ```

- Download Service Accounts as accounts folder
  
  ```
  python3 gen_sa_accounts.py --download-keys <PROJECTID>
  ```

- Create Service Accounts in New Project
  
  ```
  python3 gen_sa_accounts.py --quick-setup 1 --new-only
  ```
  
  A folder named accounts will be created which will contain keys for the Service Accounts.

---

### c) Adding SA to Google Group

- First go [HERE](https://groups.google.com/) and create a new group (**don't** add SA in the 3rd step while creating group)

- Then open your group, go to members tab and press 'Add Members'

- Copy all mails from `/accounts/emails.txt` and paste them in 'Group members' field, then press 'Add Members'

- Then open your Team Drive and add this google group (it will be something like [blahblah@googlegroups.com](mailto:blahblah@googlegroups.com)) as 'Content Manager'. Done!!!

---

### d) Generate Database

**1. Using Railway**

- Go to [railway](https://railway.app) and create account
- Start new project
- Press on `Provision PostgreSQL`
- After creating database press on `PostgresSQL`
- Go to `Connect` column
- Copy `Postgres Connection URL` and fill `DATABASE_URL` variable with it

**2. Using Heroku PostgreSQL**

[![](https://img.shields.io/badge/See%20Dev.to-black?style=for-the-badge&logo=dev.to)](https://dev.to/prisma/how-to-setup-a-free-postgresql-database-on-heroku-1dc1)

**3. Using ElephantSQL**

- Go to [ElephantSQL](https://elephantsql.com) and create account
- Hit `Create New Instance`
- Follow the further instructions in the screen
- Hit `Select Region`
- Hit `Review`
- Hit `Create instance`
- Select your database name
- Copy your database url, and fill `DATABASE_URL` variable with it

---

### e) Multi Search IDs

- To use list from multi TD/folder. Run driveid.py in your terminal and follow it. It will generate `drive_folder` file or you can simply create `drive_folder` file in working directory and fill it with the below format:
  
  ```
  MyTdName1 folderID/TD-ID IndexLink(if available)
  MyTdName2 folderID/TD-ID IndexLink(if available)
  ```

---

### f) Gdtot Cookies

To Clone or Leech gdtot link follow these steps:

1. Login/Register to [gdtot](https://new.gdtot.top)

2. Copy this script and paste it in browser address bar
   
   - **Note**: After pasting it check at the beginning of the script in broswer address bar if `javascript:` exists or not, if not so write it as shown below
     
     ```
     javascript:(function () {
     const input = document.createElement('input');
     input.value = JSON.stringify({url : window.location.href, cookie : document.cookie});
     document.body.appendChild(input);
     input.focus();
     input.select();
     var result = document.execCommand('copy');
     document.body.removeChild(input);
     if(result)
     alert('Cookie copied to clipboard');
     else
     prompt('Failed to copy cookie. Manually copy below cookie\n\n', input.value);
     })();
     ```

3. After pressing enter your browser will prompt a alert

4. Now you'll get this type of data in your clipboard
   
   ```
   {"url":"https://new.gdtot.org/","cookie":"PHPSESSID=k2xxxxxxxxxxxxxxxxxxxxj63o; crypt=NGxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxWdSVT0%3D"}
   ```

5. From this you have to paste value of PHPSESSID and crypt in config.env file

---

### g) Yt-dlp and Aria2c Authentication Using .netrc File

- For using your premium accounts in yt-dlp or for protected Index Links, create .netrc file according to following format:
  
  **Note**: Create .netrc and not netrc, this file will be hidden, so view hidden files to edit it after creation.

**Format**:

```
machine host login username password my_password
```

**Example**:

```
machine instagram login anas.tayyar password mypassword
```

> **Instagram Note**: You must login even if you want to download public posts and after first try you must confirm that this was you logged in from different ip(you can confirm from phone app).

> **YouTube Note**: For YouTube authentication use [cookies.txt](https://github.com/ytdl-org/youtube-dl#how-do-i-pass-cookies-to-youtube-dl) file.
> For Index Link with only password without username, even HTTP auth will not work, so this is the solution.
> 
> ```
> machine example.workers.dev password index_password
> ```

- Multiple accounts of different hosts can be added each separated by a new line.
