## Turn off IE Enhanced Security
AWS EC2 (Win Server 2016) always have this and restricts almost every site. It would prevent you from downloading Chrome, Ruby or any application. You need to turn this off.
1. Open Server Manager (search for this on the windows task bar)
2. Click Local Server
3. In the Properties section, click IE Enhanced Security Configuration. 
4. Set this to off (for users or administrators - depends on your usecase)

## Install Applications
### Install Chrome
Download and install google chrome. 
### Install Git
Search for git for windows usually brings up git-scm.com
Download and execute the exe file.
### Generate SSH keys for git
* Open a git bash window.
* Run ssh-keygen.exe
* Hit enter for passphrase
* Open file .ssh/id_rsa.pub and copy to github
### Install Ruby for windows
Search for install ruby for windows, this will give you https://rubyinstaller.org/downloads/
Download and execute the ruby+DevKit. To verify if ruby was installed, run in powershell<br/>
        `ps> ruby -v`
 
### Install Rails
Open powershell and install using gem<br/>
        `ps> gem install rails`



