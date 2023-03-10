# How to host a resume on GitHub Pages?

The purpose of the README.md file is to provide instructions on how to host a resume on GitHub Pages using some of the tools outlined in Andrew Etter's book, **Modern Technical Writing**. Specifically, in this context, the tools mentioned are Markdown, GitHub Pages, and Jekyll.

*Andrew Etter points out that static sites are especially suitable for hosting on GitHub due to their speed, simplicity, portability, and security, as well as the ease of testing and deploying with a static site generator such as Jekyll. Additionally, by using GitHub Pages to host static sites you can simplify the contribution process.*

Interested in reading **Modern Technical Writing**, visit the purchase link under [additional resources](#additional-resources).

## Prerequisites

Before following this tutorial, there are a few prerequisites that you should have in place. These include:
- Familiarity with Markdown
- Your resume in Markdown format
- A GitHub account
- The static site generator Jekyll installed on your computer.

*The tools mentioned above are based on some of the specifications mentioned in the Andrew Etter's book such as using lightweight Markup like  Markdown, using Distributed Version Control like GitHub and making static sites using static site generator like Jekyll.*

Explore [additional resources](#additional-resources) such as the Markdown Tutorial, GitHub Tutorial, or Jekyll Installation Tutorial to further enhance your understanding. 

## Instructions

### Step 1: Create a GitHub Account
 
- To get started, the first step is to create an account on [GitHub](https://github.com/). 

**Note**: If you already have a GitHub account, you can skip this step and proceed to the next one.

### Step 2: Search for themes
- After creating an account on GitHub, you can search for a Jekyll theme that is visually appealing, easily functional and supported by GitHub Pages.

*Andrew Etter emphasizes the importance of making content both beautiful and functional by ensuring that it is easily discoverable, scannable, and searchable. Using a Jekyll theme is a great way to achieve these goals.*

Check out [additional resources](#additional-resources) for recommended themes and to find great Jekyll themes online.

### Step 3: Fork the repository
 - After selecting the theme, fork the repository by browsing to the GitHub project link mentioned on the selected theme's website, and click **`Fork`**.
 
    ![Fork a repository](./images/fork-a-repo.png)

 - Name the repository as **`github-username.github.io`** and click **`Create fork`**.

    ![Create a fork](./images/create-a-fork.png)

  *As per the documentation on GitHub, a fork repository shares the same code and visibility as the original "upstream" (the one that is forked) repository and is used when the user does not have a access to change or modify the original code.*

To learn more about GitHub in depth, access the [additional resources](#additional-resources) provided.

### Step 4: Edit the **`_config.yml`** file
- After successfully creating a fork repository, you can edit the **`_config.yml`** to enter the changes accordingly.
- Edit the **`_config.yml`** by clicking on the file name on the GitHub repository and then select the :pencil2: **`edit`** option to add your changes.

To delve deep into the configurations of a **`YAML`** file check out [additional resources](#additional-resources).

### Step 5: Commit your changes
- After editing the **`_config.yml`** file, commit the changes to the master branch according to your resume specifications.
- Commit the changes by scrolling to the bottom, type a message by replacing **`Create README.md`** and click **`Commit changes`**.

    ![Commit a Change](./images/commit-changes.png)

### Step 6: Inspecting the hosted resume
 **Mission accomplished!** you have successfully created and hosted your resume using GitHub Pages.

 To check the website where the resume is actually hosted, open a web browser and type the url: **`github-username.github.io`**.

 *This website uses Jekyll in the background to convert the specifications mentioned in the* **`_config.yml`** *file and uses GitHub actions to build the site and deploys it on the* **`github-username.github.io`**.

### Preview of the hosted resume:

![Resume Gif](./images/resume-site.gif)

## [Additional Resources](#additional-resources)

The additional resources that are very useful in the process are listed below:

- Link to a great [Markdown Tutorial](https://www.markdowntutorial.com/)
- Link to an awesome [GitHub Tutorial](https://docs.github.com/en/get-started/quickstart/hello-world)
- Purchase link for Andrew Etter's book, [Modern Technical Writing](https://www.amazon.ca/Modern-Technical-Writing-Introduction-Documentation-ebook/dp/B01A2QL9SS).
- Interested in knowing more about YAML(file.yaml) or YML(file.yml), [check this tutorial](https://www.w3schools.io/file/yaml-introduction/).
- Visit this link to install [Jekyll](https://jekyllrb.com/docs/installation/) on your personal computer
- Below are two Jekyll themes that I would highly recommend, but you can look for other Jekyll themes [here](https://jekyll-themes.com/categories/#resume).

    - [Modern Resume Theme by James Grant](https://jekyll-themes.com/modern-resume/)
    - [Gradfolio Jekyll Theme by Jitin Nair](https://jekyll-themes.com/gradfolio-jekyll-theme/)

## Authors and Acknowledgments

The inspiration behind this site comes from the advice presented in the book **_Modern Technical Writing_** by **_Andrew Etter_**. The book has influenced this project by suggesting comprehensive guidance on standard practices, tools, techniques, and collaboration platforms for technical documentation.

The original theme of the hosted resume was developed by **_[James Grant](https://www.jameswgrant.co.uk/)_** using Jekyll and GitHub Pages as an open source project, **_[modern-resume-theme](https://github.com/sproogen/modern-resume-theme)_**.

The contributions of **_Daniel Debassige_** , **_Omar Taha_**, and **_Eddie Wat_** have been valuable assets in the development of this README file. Their constructive feedback has driven the polishing of the file.

## FAQs

### Why is my resume not showing up?
 - Verify that the name of the repository is **`[github-username.github.io]`** on GitHub, if not you can change the name by navigating to **Repository Settings &rarr;** **General &rarr;** **Repository Name** and, enter the name specified and click **Rename**. 
 -  Verfiy that GitHub Pages is hosting your resume from **`master`** branch of your repository, if not you can change the build and deployment branch by navigating to **Repository Settings &rarr; Pages &rarr; Build and Deployment**. 
       - Ensure that **Source** is set to the option of **`Deploy from a branch`** and  **Branch** is set to the option of **`master`** and the as directory **`/(root)`**, click **`Save`**.  

### How can I enable/disable Dark Mode?
 - To configure the **Dark Mode**, open **`_config.yml`**
 - Search for the content-type **`darkmode:`** and change the options as given below:
    - **`darkmode: true`** : this option will enable dark mode regardless of users device preferences.
    - **`darkmode: false`** : this option will disable dark mode for the theme but will respect of device preferences.
    - **`darkmode: never`** : this option will disable dark mode regardless of device preferences.

### How can I run the site locally?

 Verify that you have **`Ruby`** and the gems for **`Jekyll`** installed locally. You can find out how to do that under [additional resources](#additional-resources).
 - **Fork** or **Clone** this repository locally. To know more about the process visit [this website](https://docs.github.com/en/get-started/quickstart/fork-a-repo).
 - After forking or cloning the repository, open a **`terminal`** window in the repository. 
 - Type the command **`bundle install`**.
 - To build and execute the site locally, type **`bundle exec jekyll serve`**.
 - To check the website, open your browser to http://localhost:4000.