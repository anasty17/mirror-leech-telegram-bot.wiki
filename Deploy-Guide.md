### This is an extensively detailed guide to deploying the bot, lets get started 🐱‍💻

For deploying on Heroku, you have two way:

1. Deploy via your PC (assuming you have Windows/Linux)

2. Deploy via Goorm IDE (a free online CLI/terminal).

For deploying on VPS, proprietary steps, if any, are shown. Most of the steps are common.

---

## 0. <u>Prerequisites</u>

### • PC/VPS

        1. Python (don't forget to [add it](https://www.geeksforgeeks.org/how-to-add-python-to-windows-path/) to PATH)

        2. Git (download [here](https://git-scm.com/download), install with default options)

        3. Heroku CLI (for WSL, use [this](https://devcenter.heroku.com/articles/heroku-cli#standalone-installation) method) and Heroku [account](https://signup.heroku.com)

        4. WSL (if you have [Windows](https://docs.microsoft.com/en-us/windows/wsl/install))

### • Goorm IDE (easy way)

        1. Goorm account ([here](https://ide.goorm.io/))

        2. Heroku account ([here)](https://signup.heroku.com)

---

## 1. <u>Getting things ready</u>

### a) On PC

- Navigate to the folder in which you would like to clone the repo. Right click and choose 'Git Bash Here'. Now run the command
  
  ```git
  git clone https://github.com/anasty17/mirror-leech-telegram-bot mirrorbot && cd mirrorbot
  ```

> Use your own fork/clone link if you want to make changes or want to use `UPSTREAM_REPO` var

### b) On Goorm IDE

- Go to [ide.goorm.io](http://ide.goorm.io/) and make a new account if you don't have one

- Then go to dashboard, press 'New Container'

- Use any name, any server region, make it private, and select 'Python' stack, and create (Ignore other configs)

- Wait until it's done, then run the container

- A new tab will be opened, click here to open terminal

- Now, to clone the repo to the container, run this command
  
  ```git
  git clone https://github.com/anasty17/mirror-leech-telegram-bot
  ```

### c) For VPS

- Clone this repo:
  
  ```
  git clone https://github.com/anasty17/mirror-leech-telegram-bot mirrorbot/ && cd mirrorbot
  ```

- For Debian based distros
  
  ```
  sudo apt install python3
  ```
  
  Install Docker by following the [official Docker docs](https://docs.docker.com/engine/install/debian/) or by commands below.
  
  ```
  sudo apt install snapd
  sudo snap install docker
  ```

- For Arch and it's derivatives:
  
  ```
  sudo pacman -S docker python
  ```

- Install dependencies for running setup scripts:
  
  ```
  pip3 install -r requirements-cli.txt
  ```

---

## 2. <u>Getting credentials.json</u>

- Firstly, goto [Google Cloud Console](https://console.developers.google.com/apis/credentials) using the right Google account

- Then select 'Create Project' and name it whatever you want and create.

- On the left menu, go to the 'OAuth consent screen', Press 'External', and create

- Fill app name whatever you want

- Fill your gmail in 'User support email' and 'Developer contact information', and ignore other fields, then press 'Save and Continue'

- Press 'Save and Continue' again to skip the scopes step

- Press 'Add Users' and add your gmail as tester, press 'Save and Continue'

- Press 'Back to Dashboard'

- Now on the left menu go to 'Credentials' tab, then 'Create Credentials', then 'OAuth client ID'

- In application type, select 'Desktop app' and name it whatever you want and create

- This will appear, download it and rename it as 'credentials.json'

> Pro Tip:
> 
> The URL of this page will have something like `project=cool-arch-335412`. Here, `cool-arch-335412` is the Project ID, if you ever need it.

---

## 3. <u>Setting up Config File</u>

- Rename `config_sample.env` to `config.env`

- Remove first two lines saying
  
  ```
  # Remove this line before deploying
  _____REMOVE_THIS_LINE_____=True
  ```

- Fill up rest of the fields. Meaning of each field is discussed below:
  
  #### 1. Required Fields
  
  <details>
  <summary><b>Click here for more details</b></summary><table>
      <thead>
          <tr>
              <th align="center">Variable</th>
              <th>Description</th>
          </tr>
      </thead>
      <tbody>
          <tr>
              <td align="center"><code>BOT_TOKEN</code></td>
              <td>The Telegram bot token that you get from <a href="https://t.me/BotFather">@BotFather</a>.</td>
          </tr>
          <tr>
              <td align="center"><code>GDRIVE_FOLDER_ID</code></td>
              <td>This is the Folder/TeamDrive ID of the Google Drive Folder to which you want to upload all the mirrored items.</td>
          </tr>
          <tr>
              <td align="center"><code>OWNER_ID</code></td>
              <td>The Telegram User ID (not username) of the Owner of the bot.</td>
          </tr>
          <tr>
              <td align="center"><code>DOWNLOAD_DIR</code></td>
              <td>The path to the local folder where the downloads should be kept.</td>
          </tr>
          <tr>
              <td align="center"><code>DOWNLOAD_STATUS_UPDATE_INTERVAL</code></td>
              <td>A short interval of time in seconds after which the Mirror progress/status message is updated. (Recommended to keep it <code>10</code> seconds at least)</td>
          </tr>
          <tr>
              <td align="center"><code>AUTO_DELETE_MESSAGE_DURATION</code></td>
              <td>Interval of time (in seconds), after which the bot deletes it's message and command message which is expected to be viewed instantly.<br/>
              (NOTE: Set to<code>-1</code>to disable auto message deletion)</td>
          </tr>
          <tr>
              <td align="center"><code>IS_TEAM_DRIVE</code>><br/>(bool)</td>
              <td>If you entered TD ID or folder ID of folder which belongs to a TD, in <code>GDRIVE_FOLDER_ID</code>, then <code>True</code>, else <code>False</code>.</td>
          </tr>
          <tr>
              <td align="center"><code>TELEGRAM_API</code></td>
              <td>This is to authenticate your Telegram account for downloading Telegram files. You can get this <a href="https://my.telegram.org">here</a>.<br/>
              (NOTE: DO NOT put this in quotes)</td>
          </tr>
          <tr>
              <td align="center"><code>TELEGRAM_HASH</code></td>
              <td>This is to authenticate your Telegram account for downloading Telegram files. You can get this <a href="https://my.telegram.org">here</a>.</td>
          </tr>
      </tbody>
  </table>
  </details>
  
  #### 2. Optional Fields
  
  <details>
  <summary><b>Click here for more details</b></summary>
  <table>
      <thead>
          <tr>
              <th align="center">Variable</th>
              <th>Description</th>
          </tr>
      </thead>
      <tbody>
          <tr>
              <td align="center"><code>DATABASE_URL</code></td>
              <td>Your Database URL. Follow this <a href"https://github.com/anasty17/mirror-leech-telegram-bot/wiki/Extras#d-generate-database">Generate Database</a> to generate database. Data saved in Database: auth and sudo users, leech settings including thumbnails for each user and rss data.<br/>
              (NOTE: If deploying on heroku and using heroku postgresql delete this variable from config.env file. <code>DATABASE_URL</code> will be grabbed from heroku variables.)</td>
          </tr>
          <tr>
              <td align="center"><code>AUTHORIZED_CHATS</code></td>
              <td>Fill user_id (not username) and chat_id  of groups/users you want to authorize. Separate them by space.</td>
          </tr>
          <tr>
              <td align="center"><code>SUDO_USERS</code></td>
              <td>Fill user_id (not username) of users whom you want to give sudo permission. Separate them by space.</td>
          </tr>
          <tr>
              <td align="center"><code>IGNORE_PENDING_REQUESTS</code><br/>(bool)</td>
              <td>If you want the bot to ignore pending requests after it restarts, set this to <code>True</code>.</td>
          </tr>
          <tr>
              <td align="center"><code>USE_SERVICE_ACCOUNTS</code><br/>(bool)</td>
              <td>Whether to use Service Accounts or not. For this to work see <a href="https://github.com/anasty17/mirror-leech-telegram-bot/wiki/Extras#b-using-service-accounts-sa">Using Service Accounts</a> section below.</td>
          </tr>
          <tr>
              <td align="center"><code>INDEX_URL</code></td>
              <td>Refer <a href="https://gitlab.com/ParveenBhadooOfficial/Google-Drive-Index">Here</a>.</td>
          </tr>
          <tr>
              <td align="center"><code>STATUS_LIMIT</code></td>
              <td>Limit the no. of tasks shown in status message with buttons.<br/>
              (NOTE: Recommended limit is <code>4</code> tasks.)</td>
          </tr>
          <tr>
              <td align="center"><code>STOP_DUPLICATE</code><br/>(bool)</td>
              <td>If this field is set to <code>True</code>, bot will check file in Drive, if it is present in Drive, mirroring/cloning will be stopped.<br/>
              (NOTE: File will be checked using filename not file hash, so this feature is not perfect yet)</td>
          </tr>
          <tr>
              <td align="center"><code>UPTOBOX_TOKEN</code></td>
              <td>Uptobox token to mirror uptobox links. Get it from Uptobox Premium Account.</td>
          </tr>
          <tr>
              <td align="center"><code>UPSTREAM_REPO</code></td>
              <td>Your github repository link, if your repo is private add <code>https://username:{githubtoken}@github.com/{username}/{reponame}</code> format. Get token from Github settings. So you can update your appllication from filled repository on each restart.<br/>
              (NOTE: Any change in docker or requirements you need to deploy/build again with updated repo to take effect. DON'T delete .gitignore file.)</td>
          </tr>
          <tr>
              <td align="center"><code>TG_SPLIT_SIZE</code></td>
              <td>Split size of leeched files (in bytes), leave it empty for max size of <code>2GB</code>.</td>
          </tr>
          <tr>
              <td align="center"><code>AS_DOCUMENT</code><br/>(bool)</td>
              <td>Default Telegram file type upload. Empty or <code>False</code> means as media.</td>
          </tr>
          <tr>
              <td align="center"><code>EQUAL_SPLITS</code><br/>(bool)</td>
              <td>Split files larger than <code>TG_SPLIT_SIZE</code> into equal parts size (Not working with zip cmd).</td>
          </tr>
          <tr>
              <td align="center"><code>CUSTOM_FILENAME</code></td>
              <td>Add custom word to leeched file's name.</td>
          </tr>
          <tr>
              <td align="center"><code>BASE_URL_OF_BOT</code></td>
              <td>Valid BASE URL where the bot is deployed (to use qbittorrent web selection). Format of URL should be <code>http://myip</code>, where <code>myip</code> is the IP/Domain (public) of your bot or if you have chosen port other than <code>80</code> so write it in this format <code>http://myip:port</code> (<code>http</code> and not <code>https</code>).<br/>
              This var is optional on VPS and required for Heroku specially to avoid app sleeping/idling. For Heroku, fill <code>https://yourappname.herokuapp.com</code>. Still got idling? You can use <a href="http://cron-job.org">Cron Job</a> to ping your Heroku app.<br/>
              (NOTE: Don't add slash at the end)</td>
          </tr>
          <tr>
              <td align="center"><code>IS_VPS</code><br/>(bool)</td>
              <td>(Only for VPS) Don't set this to <code>True</code> even if you are using VPS, unless facing error with web server.</td>
          </tr>
          <tr>
              <td align="center"><code>SERVER_PORT</code></td>
              <td>Only For VPS even if <code>IS_VPS</code> is <code>False</code>, which is the <code>BASE_URL_OF_BOT</code> Port.</td>
          </tr>
          <tr>
              <td align="center"><code>WEB_PINCODE</code><br/>(bool)</td>
              <td>If empty or <code>False</code> means no pincode required while qbit web selection.</td>
          </tr>
          <tr>
              <td align="center"><code>QB_SEED</code><br/>(bool)</td>
              <td>If <code>True</code> QB torrent will be seeded after and while uploading until reaching specific ratio or time, edit <code>MaxRatio</code> and/or <code>GlobalMaxSeedingMinutes</code> from qbittorrent.conf (`-1` means no limit, but you can cancel manually by gid).<br/>
              (NOTE: Don't change <code>MaxRatioAction</code>. This only works with <code>/qbmirror</code> and <code>/qbzipmirror</code>.)<br/>
              (<b>Qbittorrent Note</b>: To auto cancel dead torrents after specific time, edit these two numbers (999999) in seconds. <a href="https://github.com/anasty17/mirror-leech-telegram-bot/blob/0a8a237295b86cc7ad01291657f8127820871a8f/bot/helper/mirror_utils/download_utils/qbit_downloader.py#L144">1st</a> for metadata download timeout and <a href="https://github.com/anasty17/mirror-leech-telegram-bot/blob/0a8a237295b86cc7ad01291657f8127820871a8f/bot/helper/mirror_utils/download_utils/qbit_downloader.py#L197">2nd</a> for stalled download timeout.)</td>
          </tr>
          <tr>
              <td align="center"><code>RSS_DELAY</code></td>
              <td>Time in seconds for RSS refresh interval. Recommended <code>900</code> seconds at least. Empty means 900s (default time).
          </tr>
          <tr>
              <td align="center"><code>RSS_COMMAND</code></td>
              <td>Choose command for incoming links from RSS.</td>
          </tr>
          <tr>
              <td align="center"><code>RSS_CHAT_ID</code></td>
              <td>Chat ID where bot will send the RSS links.</td>
          </tr>
          <tr>
              <td align="center"><code>USER_STRING_SESSION</code></td>
              <td>To send RSS links from your telegram account instead of adding bot to channel then linking channel to group to get RSS link, since bot will not read command from itself or other bot. To generate string session use this command <code>python3 generate_string_session.py</code> after mounting repo folder.</td>
          </tr>
          <tr>
              <td align="center">Note for <b>RSS</b></td>
              <td><code>DATABASE_URL</code> and <code>RSS_CHAT_ID</code> is required, otherwise all RSS commands will not work.</td>
          </tr>
          <tr>
              <td align="center"><code>ACCOUNTS_ZIP_URL</code></td>
              <td>Only if you want to load your Service Account externally from an Index Link or by any direct download link NOT webpage link. Archive the accounts folder to ZIP file. Fill this with the direct download link of zip file. If index need authentication so add direct download as shown below:<br/>
              <code>https://username:password@example.workers.dev/...</code></td>
          </tr>
          <tr>
              <td align="center"><code>TOKEN_PICKLE_URL</code></td>
              <td>Only if you want to load your token.pickle externally from an Index Link. Fill this with the direct link of that file.</td>
          </tr>
          <tr>
              <td align="center"><code>MULTI_SEARCH_URL</code></td>
              <td>Check <code>drive_folder</code> setup <a href="https://github.com/anasty17/mirror-leech-telegram-bot/wiki/Extras#e-multi-search-ids">here</a>. Write <code>drive_folder</code> file <a href="https://gist.github.com/">here</a>. Open the raw file of that gist, it's URL will be your required value. Should be in this form after removing commit id:<br/>
              <code>https://gist.githubusercontent.com/username/gist-id/raw/drive_folder</code></td>
          </tr>
          <tr>
              <td align="center"><code>YT_COOKIES_URL</code></td>
              <td>YouTube authentication cookies. Check setup <a href="https://github.com/ytdl-org/youtube-dl#how-do-i-pass-cookies-to-youtube-dl">here</a>. Use gist raw link and remove commit id from the link, so you can edit it from gists only.</td>
          </tr>
          <tr>
              <td align="center"><code>NETRC_URL</code></td>
              <td>.netrc file contains authentication for aria2c and yt-dlp. Use gist raw link and remove commit id from the link, so you can edit it from gists only.<br/>
              (NOTE: After editing .nterc you need to restart the docker or if deployed on heroku so restart dyno in case your edits related to aria2c authentication)</td>
          </tr>
          <tr>
              <td align="center">Note for <code>ACCOUNTS_ZIP_URL</code>, <code>TOKEN_PICKLE_URL</code>, <code>MULTI_SEARCH_URL</code>, <code>YT_COOKIES_URL</code>, <code>NETRC_URL</code></td>
              <td>All these url variables used incase you want edit them in future easily without deploying again or if you want to deploy from public fork. If deploying using cli or private fork you can leave these variables empty add token.pickle, accounts folder, drive_folder, .netrc and cookies.txt directly to root but you can't update them without rebuild OR simply leave all above variables and use private <code>UPSTREAM_REPO</code>.</td>
          </tr>
          <tr>
              <td align="center"><code>MEGA_API_KEY</code></td>
              <td>Mega.nz API key to mirror mega.nz links. Get it from <a href="https://mega.nz/sdk">Mega SDK</a> page.</td>
          </tr>
          <tr>
              <td align="center"><code>MEGA_EMAIL_ID</code></td>
              <td>E-Mail ID used premium mega.nz account<br/>
              (NOTE: You can use free account too, but download will be limited to 5GB per 6hrs.)</td>
          </tr>
          <tr>
              <td align="center"><code>MEGA_PASSWORD</code></td>
              <td>Password for that mega.nz account.</td>
          </tr>
          <tr>
              <td align="center"><code>BLOCK_MEGA_FOLDER</code><br/>(bool)</td>
              <td>If you want to remove mega.nz folder support, set it to <code>True</code>.</td>
          </tr>
          <tr>
              <td align="center"><code>BLOCK_MEGA_LINKS</code><br/>(bool)</td>
              <td>If you want to remove all mega.nz links support, set it to <code>True</code>.</td>
          </tr>
          <tr>
              <td align="center"><code>SHORTENER</code></td>
              <td>Pick any one which you want to use.<br/>
              <blockquote>Supported URL Shorteners:<br/>
              exe.io, gplinks.in, shrinkme.io, urlshortx.com, shortzon.com, bit.ly, shorte.st, linkvertise.com , ouo.io</blockquote></td>
          </tr>
          <tr>
              <td align="center"><code>SHORTENER_API</code></td>
              <td>Fill that Shortener's API key.</td>
          </tr>
          <tr>
              <td align="center"><code>PHPSESSID</code> and <code>CRYPT</code></td>
              <td>Cookies for gdtot google drive link generator. Follow <a href="https://github.com/anasty17/mirror-leech-telegram-bot/wiki/Extras#f-gdtot-cookies">these</a> steps.</td>
          </tr>
          <tr>
              <td align="center"><code>TORRENT_DIRECT_LIMIT</code></td>
              <td>To limit the Torrent/Direct download mirror size. Don't add unit, the default unit is GB.</td>
          </tr>
          <tr>
              <td align="center"><code>ZIP_UNZIP_LIMIT</code></td>
              <td>To limit the size of zip and unzip commands. Don't add unit, the default unit is GB.</td>
          </tr>
          <tr>
              <td align="center"><code>CLONE_LIMIT</code></td>
              <td>To limit the size of Google Drive folder/file which you can clone. Don't add unit, the default unit is GB.</td>
          </tr>
          <tr>
              <td align="center"><code>MEGA_LIMIT</code></td>
              <td>To limit the size of Mega download. Don't add unit, the default unit is GB.</td>
          </tr>
          <tr>
              <td align="center"><code>VIEW_LINK</code><br/>(bool)</td>
              <td>View Link button to open file Index Link in browser instead of direct download link. You can figure out if it's compatible with your Index code or not, open any video from you Index and check if its URL ends with <code>?a=view</code>, if yes make it <code>True</code>. Compatible with Bhadoo Index Code.</td>
          </tr>
          <tr>
              <td align="center"><code>BUTTON_FOUR_NAME</code> <br/><code>BUTTON_FOUR_URL</code> <br/><code>BUTTON_FIVE_NAME</code> <br/><code>BUTTON_FIVE_URL</code> <br/><code>BUTTON_SIX_NAME</code> <br/><code>BUTTON_SIX_URL</code></td>
              <td>Three buttons are already added including Drive Link, Index Link, and View Link, you can add extra buttons, if you don't know what are these entries, simply leave them empty.</td>
          </tr>
          <tr>
              <td align="center"><code>SEARCH_API_LINK</code></td>
              <td>Search API app link. Get your API from deploying <a href="https://github.com/Ryuk-me/Torrents-Api">this</a> repository.<br/>
              <blockquote>Supported Sites:<br/>
              1337x, YTS, Eztv, Torrent Galaxy, Torlock, Piratebay, Nyaasi, Rarbg, Ettv, Zooqle, KickAss, Bitsearch, Glodls, MagnetDL</blockquote></td>
          </tr>
          <tr>
              <td align="center"><code>SEARCH_PLUGINS</code></td>
              <td>List of qBittorrent search plugins (github raw links). I have added some plugins, you can remove/add plugins as you want.<br/>
              Main Source: <a href="https://github.com/qbittorrent/search-plugins/wiki/Unofficial-search-plugins">qBittorrent Search Plugins (Official/Unofficial)</a>.</td>
          </tr>
      </tbody>
  </table>
  </details>

---

## 4.1 - <u>Running Helper Script</u> (for Heroku)

- Then we have to make the helper script executable. So run this command in the Terminal
  
  ```shell
  chmod +x helper.sh
  ```

- Now you can execute the helper script by running this command, and it will guide you further
  
  ```shell
  bash helper.sh
  ```

> If you get error like this 👇,
>
> ![](https://telegra.ph/file/c0ec2e3bc8162d301a1a9.png)
>
> then run this and try again:
>```shell
>sed -i 's/\r//' helper.sh
>```

> If you get error like this 👇,
>
> ![](https://telegra.ph/file/220076cadbbff8eb76805.png)
>
> then you are probably using WSL, so remove heroku bin folder from PATH in environment variables and then run this in your linux shell, and try again:
> ```shell
> curl https://cli-assets.heroku.com/install.sh | sh
> ```

## 4.2 - <u>Deploying on VPS</u>

> **IMPORTANT NOTES**:
> 
> 1. You must set `SERVER_PORT` variable to `80` or any other port you want to use.
> 
> 2. To clear the container (this will not affect on the image):
>    
>    ```
>    sudo docker container prune
>    ```
> 
> 3. To delete the images:
>    
>    ```
>    sudo docker image prune -a
>    ```
> 
> 4. Check the number of processing units of your machine with `nproc` cmd and times it by 4, then edit `AsyncIOThreadsCount` in qBittorrent.conf.
> 
> 5. Use `anasty17/mltb-oracle:latest` for oracle or if u faced problem with arm64 docker run.
>    
>    • Tutorial Video for Deploying on Oracle VPS:
>    
>    - Thanks to [Wiszky](https://github.com/vishnoe115)
>    
>    - No need to use sudo su, you can also use sudo before each cmd
>      
>      <p><a href="https://youtu.be/c8_TU1sPK08"> <img src="https://img.shields.io/badge/See%20Video-black?style=for-the-badge&logo=YouTube" width="160""/></a></p>

### • Deploying on VPS Using Docker

- Start Docker daemon (skip if already running):
  
  ```
  sudo dockerd
  ```

- **Note**: If not started or not starting, run the command below then try to start.
  
  ```
  sudo apt install docker.io
  ```

- Build Docker image:
  
  ```
  sudo docker build . -t mirror-bot
  ```

- Run the image:
  
  ```
  sudo docker run -p 80:80 mirror-bot
  ```

- To stop the image:
  
  ```
  sudo docker ps
  ```
  
  ```
  sudo docker stop id
  ```

### • Deploying on VPS Using docker-compose

**NOTE**: If you want to use port other than 80, change it in [docker-compose.yml](https://github.com/anasty17/mirror-leech-telegram-bot/blob/master/docker-compose.yml) also.

```
sudo apt install docker-compose
```

- Build and run Docker image:
  
  ```
  sudo docker-compose up
  ```

- After editing files with nano for example (nano start.sh):
  
  ```
  sudo docker-compose up --build
  ```

- To stop the image:
  
  ```
  sudo docker-compose stop
  ```

- To run the image:
  
  ```
  sudo docker-compose start
  ```

- Tutorial video from Tortoolkit repo for docker-compose and checking ports
  
  <p><a href="https://youtu.be/c8_TU1sPK08"> <img src="https://img.shields.io/badge/See%20Video-black?style=for-the-badge&logo=YouTube" width="160""/></a></p>
