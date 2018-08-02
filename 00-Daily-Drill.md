## simplify server management
[commando.io A web based platform for running commands on servers via SSH](https://commando.io/)
## 00. Project Set-up
### tools & keys
* [Browser]()
* [Editor ]()
* [Bitvise SSH Client]()
### Name of the rose plus SEO onsite & offsite
* trends.google.com
* search auto suggestions 
* keywordtool.io
### Project Funding & Governance 
prerequisite 
* [blockstack.org](https://blockstack.org/)
* [tallycoin]()
### Multisig wallet for project members or DAOs
* [misthos.io](https://www.misthos.io/)
#### Domain name registration
* [enome](https://www.enom.com)
#### Ansible
* [ansible tutorial](https://youtu.be/icR-df2Olm8)

## 01. GitHub project repo 
* [GitHub repo]()
* [GitHub wiki]()
* [GitHub Gists](https://gist.github.com/charlesfinney)

## 02 Digital Ocean Droplet
* []()
* []()
* []()
### Install and set Zsh shell too on unbuntu
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install zsh
```
or via wget
```
sh -c "$(wget https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh -O -)"
```
check installation 
```
which zsh
```
#### result 
/usr/bin/zsh  
finney@Neo4j-workshop:~$  
  
### Make it your default shell:
```
sudo chsh -s $(which zsh)
```
install Powerlevel9K for Oh-My-ZSH
```
git clone https://github.com/bhilburn/powerlevel9k.git ~/.oh-my-zsh/custom/themes/powerlevel9k
```

change directory 
```
cd .oh-my-zsh
```
To set powerlevel9K then need to select this theme in your ~/.zshrc:
```
ZSH_THEME="powerlevel9k/powerlevel9k"
```


## Nerd fonts
* [Nerd Fonts ](https://nerdfonts.com/#cheat-sheet)

### Install Nerd Fonts
<h3><a id="user-content-linux" class="anchor" aria-hidden="true" href="#linux"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Linux</h3>
<ol>
<li>Download the <a href="https://github.com/source-foundry/Hack/releases/download/v3.003/Hack-v3.003-ttf.zip">latest version of Hack</a>.</li>
<li>Extract the files from the archive (<code>.zip</code>).</li>
<li>Copy the font files to either your system font folder (often <code>/usr/share/fonts/</code>) or user font folder (often <code>~/.local/share/fonts/</code> or <code>/usr/local/share/fonts</code>).</li>
<li>Copy the font configuration file in <code>config/fontconfig/</code> to either the system font configuration folder (often <code>/etc/fonts/conf.d/</code>) or the font user folder (often <code>~/.config/fontconfig/conf.d</code>)</li>
<li>Clear and regenerate your font cache and indexes with the following command:</li>
</ol>
<pre><code>$ fc-cache -f -v
</code></pre>
<p>You can confirm that the fonts are installed with the following command:</p>
<pre><code>$ fc-list | grep "Hack"
</code></pre>
<p>Some Linux users may find that font rendering is improved on their distro with <a href="https://wiki.manjaro.org
* []()
* []()
* []()
* []()
* []()
* []()

## [Responsive Web Design Basics](https://developers.google.com/web/fundamentals/design-and-ux/responsive/)
```
<meta name="viewport" content="width=device-width, initial-scale=1">  
<link rel="stylesheet" href="print.css" media="print">
<link rel="stylesheet" media="(max-width: 640px)" href="max-640px.css">
<link rel="stylesheet" media="(min-width: 640px)" href="min-640px.css">
<link rel="stylesheet" media="(orientation: portrait)" href="portrait.css">
<link rel="stylesheet" media="(orientation: landscape)" href="landscape.css">
<style>
  @media (min-width: 500px) and (max-width: 600px) {
    h1 {
      color: fuchsia;
    }

    .desc:after {
      content:" In fact, it's between 500px and 600px wide.";
    }
  }
</style>
```

* []()
## Testing
* Code Validation 
* [Mobile-Friendly Test](https://search.google.com/test/mobile-friendly)

## PEN Testing 
* [OWASP ZED Attack](https://www.owasp.org/index.php/OWASP_Zed_Attack_Proxy_Project)
## Marketing 
* social: Medium, Digg, printrest, tumbler, reddit, behance, videohive.net 