Joplin Pages Publisher is really easy to use. Just follow these **6 steps(within 5 minutes)**:


# Guide
## Step 0: Github ready
Get a Github account, and [generate a Github token](https://github.com/settings/tokens)(For common users, scope `public_repo` is enough), copy it to Joplin Setting Panel of Pages Publisher.

![image](https://user-images.githubusercontent.com/100001251/178020173-fdb9609d-04bb-4e4b-b459-4957fc3407d7.png)

Related Github docs about token(If you are concerned):

- [Github Official Guide of Github Token](https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token%5D)
- [which scope(s) should I provide to this token?](https://docs.github.com/en/developers/apps/building-oauth-apps/scopes-for-oauth-apps#available-scopes)


## Step 1: Open this plugin's UI
Joplin -> Menu -> Tools -> Open Pages Publisher, to open this plugin's UI.

![image](https://user-images.githubusercontent.com/100001251/178020549-109600ea-b3d5-4a82-a8ce-3fe1c1aa0f4b.png)

Now you can see four tabs on top:

1. Site
2. Pages
3. Articles
4. Github

![image](https://user-images.githubusercontent.com/100001251/178020599-1e46d3a4-d798-47d5-9df7-83faa58e3e7e.png)


## Step 2: Set up _Site_
In Site panel, you can define some global data and behavior for you site.

The _Theme_ is the most important configuration item. A _theme_ is a set of pages' templates and configuration. There is a built-in available theme named "Default". Creating you own theme is possible, but in this guide, we'll use the Default theme.

Within the Default theme, `Site Name` field is required. Fill it and save Site configuration.

![image](https://user-images.githubusercontent.com/100001251/178020655-6805be84-215d-4125-996b-315b2d0bb1fb.png)


## Step 3: Set up _Pages_
In Pages panel, we see four pages in list. This means there will be four types of page in our site, defined by the Default theme.

![image](https://user-images.githubusercontent.com/100001251/178020696-1e541b4c-b505-46dd-9c7c-0f41771c2b45.png)

These four pages are all customizable, which means we can define some data or behavior for that page. Please customize them one by one, as you like.


## Step 4: Add some _Articles_
In Articles panel, You can search some Joplin notes and add them to _Published_ area. Notes in Published area will be transformed to HTML documents, using the template defined by theme.

![image](https://user-images.githubusercontent.com/100001251/178020773-5bb0fef8-b0f2-4bdd-b920-be13a8bdd50e.png)


## Step 5: Set up _Github_ inforamtion
In Github panel, fill in your github information. For common users, User Name and Email will be enough.

![image](https://user-images.githubusercontent.com/100001251/178020852-3005a944-aec4-4317-b59b-05b449a95d01.png)


## Step 6: Generate site and Publish
Click _Generate_ button, all necessary files of your site will be generated. And then click _Publish_ button, they will be pushed into your Github repository.


Congratulation, Your Github Pages website is ready now!


# **Q&A**
**Q: Does this plugin support extended Markdown syntaxes in my notes?**

A: Yes. This plugin will respect all extended Markdown syntaxes enabled in Joplin Setting.

**Q: Does this plugin support transforming Joplin Markdown Link?**

A: Yes. But linked notes must be published articles, too.

**Q: What should I do if I have already got an existing `username.github.io` repository?**

A: You need do nothing special, just fill your Github information as usual. Attention: default target branch of Page Publisher is `main`, if your existing repository are using non-main branch(for example, `master`), you should set the right target branch in this plugin.

**Q: Does this plugin use something like `git push -f`, which will mess up my commit history?**

A: No. No `git push -f` is used.

**Q: I'm in China and Publishing failed!**

A: Retry several times, or use a network proxy to connect to Github.

# Further reading
[How to create a custom theme](https://github.com/ylc395/joplin-plugin-pages-publisher/wiki/How-to-create-a-custom-theme)