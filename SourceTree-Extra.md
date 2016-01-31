### SourceTree and Git Identity

It is possible that when setting up your repo in git it will not know about your identity. What is you identity in regards to git? Well, its your email address and your name. Github for example gives you a username and links it to your email address. Your identity is this email address so it knows what commits are yours mostly so you can get credit for them.

#### Errors! :frowning:
##### So you see this when you commit
![Please tell me who you are.](https://raw.githubusercontent.com/wiki/WCCCEDU/CPT-180-27-S2016-Course-Info/images/SourceTree/sourcetreeidentityerror.png)

Well there are lots of resources and I started by Googling "Please tell me who you are SourceTreeApp" and found.

- Settings > Edit Config File ... Then look for this section: "[user]" and remove any duplicates. (I had multiple entries of this section).
- Try modifying the option for "Use global user settings" in Repository -> Repository Settings --> Advanced
- Or this tutorial from Atlassian - (https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-clone)[https://www.atlassian.com/git/tutorials/setting-up-a-repository/git-clone]
