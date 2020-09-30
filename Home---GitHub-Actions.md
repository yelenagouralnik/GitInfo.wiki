## Agenda
### Addressing questions from previous session
### Branch restrictions
### Workflow start from an issue
### Feature Branch 
--

### Questions asked in previous session
1. How do we enforce naming branches and tags
- The answer to that is github workflow, using actions
- At the root of our repository directory, we will have a .github directory where
  github host knows there is enough metadata to execute commands
- In order to enforce some branching rules, we must add an action from  marketplace. 
[https://github.com/yelenagouralnik/GitInfo/tree/master/.github](https://github.com/yelenagouralnik/GitInfo/tree/master/.github)
# Getting Start with a workflow, using GitHub actions 

## Intro
* Automation is key in streamlining your development workflow processes. 

* GitHub Actions is one of the tools that helps dev teams to automate agreed upon, custom software development life cycle. 

## Assumptions
* Familiarity with git commands
* General knowledge of how GitHub works
* You already know how a GitHub action functions
> Chapter 2 Slide 3

* **Important:** If you're collaborating or contributing to any software project in **any way**, you're part of the workflow. 
It doesn't matter how big or small your contributions are. 

> Chapter 2 Slide 4
* This demo is an example of how to use a github action to enforce end-to-end testing right away. 

> Chapter 2 Slide 5
GitHub actions helps us take a simple approach and design a workflow that meets our needs, while adding the collaboration‑rich features of GitHub to foster a parallel developer environment and create a better software delivery experience that is built all around GitHub Actions.
> Chapter 2 Slide 6

### GitHub
Workflow that github uses in its development process. It's a simplified flow. 
Light weight, branch-based workflow. 
Here we branch off of master so we don't affect 

### GitHob flow as a parallel environment

<p>The GitHub flow is a lightweight, branch‑based workflow that supports teams and projects where deployments are made regularly. </p>

<p> When we want to make changes to our code in our Git repository, we branch off of master or the production branch so that we have a parallel environment to make our changes without affecting the code that is live and deployed into production.</p>

### Adding github actions to your existing GitHub Flor or Gitflow
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/GitHubCi.png)

* Looking at your supercharged GitHub flow, where would GitHub Actions take place? 

* You can apply existing GitHub Actions or you can create your own GitHub Actions to essentially any stage in the GitHub workflow. 
  
* GitHub actions enables you to create custom software development lifecycle workflows or SDLCs directly into your GitHub repository. 
  
* You can use GitHub Actions to listen when specific activities occur on GitHub at a scheduled time or when an event outside of GitHub occurs. 

* Instead of using CI or CD integrations, with GitHub Actions, you can build end‑to‑end CI and CD capabilities built directly into your GitHub repository. 
  
## Github Action in Action
### Demo: simple Hello World workflow
* create a new repository
* Got to the Actions tab
* Initialize suggest workflow
  * Initialize a workflow creates the required .github/workflow folder where we can keep our workflows
  * Because this is a change to the github repo, a new branch will be created
  * If you had any rules set up on any branch already, this workflow will follow those rules
  * On the right, we have quickinks in cae you need them
* Click Start commit button and enter something like 'add simple-workflow.yml'
* To see what happened to our github action, go to the Actions tab:
  * clicking on it bring us to the Actions page where we see a log of our workflows. 
  * There is only one workflow listed.
  * There is filter functionality where you can look at all the workflows.
* Click on the workflow name to give us more information on what happened when that workflow ran. 
    * anatomy of the workflow file
      *  A workflow file is created at the *root* of the repository under the *.github* directory and in the workflows folder. 
      *   this is where workflow.yml file goes and triggers actions
      *   The first thing defined in the workflow file is the name of the workflow. 
      *   You can create more than one workflow in a repository, 
          *   You must store all workflows in that .github/workflows directory in the root of your repository. 
      ## Workflow Trigger
      *   The next block in the workflow is all about how this workflow will be triggered. 
      *   In order for GitHub Actions to be effective, we only want our workflows to run when specific events occur within our repository on GitHub suchas as commit, merge pull request, or an issue is created
      *   To trigger a workflow after an event happens on GitHub, add on: and an event value after the workflow name. 
      *   So, for example, our workflow is triggered when one of two events occur, a push or when a pull request is opened. 
      *   we can also filter for specific branches, tags, or even paths. In our workflow, we have defined that this workflow is triggered when a push occurs, but only on the master branch. And similar to this, this workflow is also triggered when a pull request is opened, but again, only on the master branch. So any pushes to a branch that is not master won't trigger this workflow.
  
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/GitHubCiActions.png)

* This example will be triggered when a push event occurs on the master branch, but only for commits that are pushed to the v1 tag and also only files that are in the test directory. 

### Actions
* Now that we have defined when our workflow will be triggered, we need to define what will actually happen when this workflow starts. This is where we define our actions. 
* Actions are the individual tasks that you combine as steps to create a job. 
* Actions are the smallest portable building block of a workflow. 
  
* These workflows must have at least one job, and jobs contain a set of steps with actions or run commands or even API calls that will execute when the workflow is triggered. 
* You can create your own actions or use actions shared by the GitHub community and then customize them as needed. Nested under jobs is the defined job named build. 
* The build name was used as a default name when we created this workflow file, and we can change this to better reflect the name of our job and something I highly recommend when working with several other jobs. S

### Runner
* Under this job, we have what is called a runner. A runner is any machine with the GitHub Actions Runner application installed, and you can run these workflows on GitHub‑hosted runners or self‑hosted runners. Jobs can run directly on a machine or in a Docker container, and these runners are specified for each job in our workflow by using runs: on and then the runner type or workflow label. 
* In our workflow, our defined runner type is ubuntu‑latest. This is a GitHub‑hosted runner. If you use a GitHub‑hosted runner, each job runs in a fresh instance of a virtual environment that is specified by what GitHub‑hosted runner type you defined. 
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/GitHubHostedRunners.png)

* Currently, these are the available GitHub‑hosted runner types. 
  * If we want to run our job on the latest Ubuntu virtual environment, 
  * Workflow label can be specified. Or we can also specify the specific version that we want, such as Ubuntu 18.04.
  *  When it comes to self‑hosted runners, self‑hosted runners offer more control of hardware, operating system, and software tools than what a GitHub‑ hosted runner can provide. 
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide1XSelfHostedRunners.png)
_insert slide here_ slide 12 chapter 2
  *  With self‑hosted runners, you can choose to create a custom hardware configuration with more processing power or memory to run larger jobs, 
  *  install software available on your local network, and 
  *  choose an operating system not offered by GitHub‑hosted runners. 
  *  Self‑hosted runners could be physical, virtual, in a container, on premise, or even in the cloud, and this list of operating systems are currently supported for this self‑hosted runner application. 
  
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide2_GitHubHosterRunner.png)
  *  All self‑hosted runners get this self‑hosted label, and each self‑hosted runner has labels for its operating system and system architecture. 
*  Let's now go back to our workflow file. 
### Steps for Jobs
*  A step is an individual task that can run commands or actions. And the cool thing about steps within a job, each step in a job will execute on the same runner that we defined. This allows any actions in the job to share information. 
*  Under steps, we have a standard action that is being used. There are several standard actions that you can use in your workflow.
  ### Checkout action 
*  The checkout action is a standard action that you must include in your workflow before other actions when your workflow requires a copy of your repository's code, such as when you're building and testing your repository or using continuous integration or when there's at least one action in your workflow that is defined in the same repository.
*   Not all steps run actions, but all actions run as a step as this is what we see next in a workflow file. 
*   After we use the checkout@v2 action to check out our repository so that our job can access it, we then Run a command named run a one‑line script that runs a simple echo Hello, world to the runner shell, which again is on ubuntu‑latest as defined above. 
*   And just below this one, we have another set of commands named Run a multi‑line command that runs a two‑line command to print Add other action to build, test, and deploy your project. These commands are just simple echo commands that print these messages to our runner shell when our workflow is triggered. But how it works is really cool, and it's going to set the stage for how we build upon this later in this course.

## Chapter 2 Navigating workflow run logs
* Navigation to 'Actions' tab
* Click on the workflow > job name
### Actions page 
* allows you to view:
  * status and results of each step in your workflow
  * cancel opinion workflow, 
  * debug and  rerun a failed workflow, 
  * search and download logs and 
  * download artifacts. 
 
 1. Click on the workflow we ran earlier
 2. Click name of the job on the left, 
 3. Set Up Job - gives us a current runner version for what we specified and two more drop‑downs for the operating system and the virtual environment. 
    1. We should see information about the latest OS in the VE
    2. should give us more information on our Ubuntu version environment. 
    3. And clicking these drop‑downs confirms what we expected to see.
    4. Information about this action checking out our repository so our build job can then access it. 
       1. clicking the drop‑down, we have some information on just that.
       2. Next, it gets the Git version that we are currently using to a version control our Git repository on GitHub.
       3. it creates an empty Git repository with the git command, git init, and then runs some Git commands to optimize this process, such as disabling garbage collection and setting up authentication. 
       4.  fetch our Git repository on GitHub to pull down that information to our virtual environment.
       5.   And looking at the log, it should look very similar to those of you that have cloned or fetched Git repositories from the command line before because essentially it's doing just that. And since our action used a fetch to pull down our repository, a fetch just brings down that repository, it still needs to check out the latest commit on our repository so it has a reference point to work off of. And again, that's exactly what we see next. 
     1. This action runs the Git command git log ‑1, which will output the latest commit on our repository that will be used as the reference point from our repository. 
     2. below the full commit SHA ID with the associated author, timestamp, and commit message that was used.
     3.  Since our commit to add the workflow file is the latest commit on this repository for the branch we are checking against, which is master, our commit is the one being used as the latest reference point. 
   
## Action Events and the GitHub API
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide14ActionEvents.png)
* So let's go into a little more detail events, where we can find more information to customize our workflows based on the actions and commands that we want to run. 
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide15.png)
* We can configure our workflows to run when:
  *  specific activity on GitHub happens
     *  commits 
     *  pull requests
     *  issues
  click
     *  scheduled events 
     *  outside events using GitHub API to trigger a webhook event called repository_dispatch.

![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide16.png)

     *  Our first mentioned event, these GitHub events, are repository webhooks to specify which events triggered the associated webhook that the workflow would then listen for.
     *  
## Listening for events
* From our workflow file, we saw that these events are defined with `on:` at the top of the file and then the event or events that we want to listen for.  

* A simple event to listen for a push is done simply with on: push. And if we want a trigger to occur for a list of events, for example a push or a pull request, we can use on push, pull_request. 
#
* However, some events have more than one type that will trigger the event. 
In these situations, you can specify which activity type for that event will trigger the workflow run, which will give you more granular control over exactly how and when you want your workflow to be triggered from an event. 

## List of github events
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide17.png)

* For a pull request event, the activity types that you can key off of are: look at slide 16
* By default, all of these activity types will trigger the workflow run if we just have pull_request as our event that is being listened for. 
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide18.png)
* However, we can limit our workflow runs to specific activity types for this event. 
* So, for example, if we only wanted our workflow run to initiate when the activity type is of assigned and unassigned, then we could use the types keyword under our event and then only include the activity types that we want to listen for. 
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide19.png)
* Another example could be for an issue_comment event, which has the activity types of created, edited, and deleted. 
* If we only wanted created and deleted, we could have our event types as just created and deleted. 
### Rest API Reference
* Now as you can imagine, pretty much every GitHub activity is associated with a GitHub event that we can listen for or trigger our workflow runs. And navigating to GitHub's REST API version 3 developer documentation will give you the list of all available event types and payloads that you can listen for. And scrolling down to a random event, let's pick the issues event, which will give us a list of activity times for the issue event that will be triggered for an issue. And the same pattern follows all other event types. 
### Schedule a workflow
* The second type of events that we mentioned were scheduled events. 
* You can schedule a workflow to run at a specific UTC time using cron syntax. 
* Your workflow runs are triggered by using a schedule. 
  * Scheduled workflows run on the latest commit on the default or base branch. 
    * And the shortest interval that you can run scheduled workflows is once every 5 minutes. 
    * So, as an example, if we wanted to trigger our workflow every 15 minutes, we would add the keyword schedule as our event and then specify the schedule using cron syntax identified with cron and then our schedule.
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide20.png)
  *  For some quick context, cron syntax has five fields separated by a space and each field representing a unit of time,
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide21.png)
  *  starting from left to right with minute, hour, day of the month, month, and then day of the week, and you can use operators in any of these five fields. 
### External Events
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide22.png)
  *  Our third type of event are these external events. By using external events, you can use the GitHub API to trigger a webhook event called repository_dispatch when you want to trigger a workflow for activities that happens outside of GitHub.
     *   We won't be going into a lot of detail with this type of event. 
     *   But to cover the basics, to trigger the custom repository_dispatch webbook event, you need to send a post request to a GitHub API endpoint and then provide an event type name to describe the activity type that you want.
     *   And then to trigger a workflow run in your workflow file, you also need to configure your workflow to use the repository_dispatch event, similar to what we've done previously. 
     *   So, for example, a repository_dispatch event for types of opened and deleted would look like this. 

## Understanding the Role of Repository Secrets
### Environment Variables and Secrets
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide23.png)
     *     But from here, let's move on to the topic of understanding environment variables and encrypted secrets.

* When it comes to authentication, you can use encrypted
  *  secrets, 
  *  variables, and 
  *  tokens in your workflows 
* to protect your repository and store sensitive information.

* secrets are encrypted environment variables that you can create in your GitHub repository that you can use in your workflows. 
* To make a secret available to an action, set the secret as an input or environment variable in your workflow file.
> Some actions in your workflow file will require authorization as a secret input before it will work with the appropriate permissions. 

* To provide an action with a secret as an input or environment variable, you can use the *secrets context*, 
 which will access your stored secrets, and then you can pass the name of this secret you want to use. 
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide24.png)
* You can set these secrets as an input, as shown here by using `with:`, and then giving it a name for the workflow file. 
* One secret that is automatically generated to use in our workflow is called a GitHub token. 
  * where does this token come from? 
    * When you enable GitHub Actions, GitHub installs a GitHub app on your repository. The GitHub token secret is a 
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide25.png)
  * GitHub app installation access token that you can use to authenticate on behalf of the GitHub app installed on your repository. The token's permissions are limited to the repository that contains your workflow. So just like any other secret, to use the GITHUB_TOKEN secret, you need to reference it in your workflow file. 
    * You need to pass this token as an input to an action that requires it or to make authenticated GitHub API calls. 
    * For example, the labeler action, as shown below, is a pull request labeler that triages pull requests based on the paths that are modified in that pull request. 
    * [https://github.com/actions/labeler](https://github.com/actions/labeler)
      * The action requires the GITHUB_TOKEN as a value of the repo‑token input parameter. 
  
  ### API calls
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide26.png)
  * The other example we mentioned was to use this token for making API calls instead of being used as an input for an action. 
  * This next example is a workflow that will create an issue on a commit when a push is initiated to a repository.  


## GitHub Actions: Core Concepts Overview

![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide43.png)

<p>To make sure that we have a clear overview of what we're working with and a little of what's to come. </p>

Actions are the reusable units of code.
> Not to be confused with GitHub Actions, which, again, is that name of the overall process.
 
<p>These actions are the individual tasks that you combine as steps to create a job in your workflow file.
To use an action in a workflow run, you must include it as a step. </p>

### Artifacts

Artifacts are the files created when you build and test your code. 
These could be binary, package, or log files. 

### Continuous Integration

![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide32.png)

* With GitHub Actions, we can create custom CI workflows that automate building and testing of our code, 
* Can view the status of our code changes and detailed logs for each action in our workflow. 

### Continuous Deployment

![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide34.png)

* Continuous deployment builds upon continuous integration. 
  * When new code is committed and passes any CI tests, the code can be automatically deployed to a production environment. 
  * With GitHub Actions, we can create custom CD workflows to automatically deploy our code to any cloud self‑hosted service or platform for our repository.
  * Events are the specific activities that trigger a workflow run. 
  * Most events have activity types that we can identify if we only want to trigger our workflow run for a specific activity type within that event, and these are passed in a workflow file using the `on:`.
    *  You can provide a single event, an array of events, or an array of event activity types. 
    *  You can use cron jobs to schedule a workflow run based on a schedule instead of an event. 
### Runners 
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide36.png)
 * Next, we have runners. This tells our workflow run where the virtual environment will be. These are any machines with the GitHub Actions Runner application installed. 
 * For GitHub‑hosted runners, GitHub hosts Linux, Windows, and macOS runners that run in a fresh instance of a virtual machine that includes commonly used preinstalled software. 
   * GitHub performs all upgrades and maintenance of GitHub‑hosted runners so you cannot customize the hardware configuration. 
   * A runner will wait for an available job that is kicked off when an event is triggered. 
   * When a runner picks up a job, it runs the job's actions or steps and then reports the progress, logs, and final results back to GitHub. 
   * Can also only run one job at a time. 
   * Self‑hosted runners are the machines where you manage and maintain the runner application. 
   * Self‑hosted runners offer more control of hardware, operating system, and software tools than what GitHub‑hosted runners provide, but there's more setup than a pre‑configured, no‑hassle GitHub runner, which is what we'll only be using in this course. 
  ### workflow job
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide38.png)
   * A job consists of one or more steps, and each step in a job executes on the same runner, which allows for information sharing. 
   * Jobs can run independently or sequentially. 
   * A step is a set of tasks that can be executed by a job. 
     * Steps can run commands or actions. 
  ### Workflow File

![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide40.png)

 * The workflow file, which is the YAML file that defines our workflow configuration with at *least one* job. 
 * This file lives in the *root* of your GitHub repository in the `.github/workflows` directory. 
  ### Workflow Run

![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide42.png)

 * And lastly, well, there's a little bit more than this, but this will be good for now, is the workflow run. This is the instance of your workflow that runs when the pre‑configured event occurs. You can see the jobs, actions, logs, and statuses of each workflow run in the actions log on GitHub's Actions page.

* clone this repository https://github.com/a-a-ron?tab=repositories

## GitHub Hero
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter2Slide43.png)
 
 * For a quick summary, we learned about the roles of actions, artifacts, CI and CD, events, runners, jobs and steps, the workflow file as a whole, and what a workflow run is inside of that workflow file. 
  
 * It's important to understand the relationship between these different objects or how they work together because it will be easier to focus on what they can do rather than what they actually do.
 *  We covered this previously, but GitHub Actions gives you the ability to automate a workflow from idea to production in a way that works the way that you want it. 
 *  Essentially, it's a way to add some cool automations to your GitHub repository both in how you can work in a team, the project management side of it, as well as all the steps along your development workflow while working with your source code, things like continuous integration or CI, running tests, and deployments. 
 *  But real quick before we dive into our next project, I want to show you a helpful and fun resource to learning and playing around with GitHub Actions: [https://github-actions-hero.now.sh/playground](https://github-actions-hero.now.sh/playground) 
    *  Series of interactive tutorials for the GitHub Actions workflow syntax with an emulated workflow parser and runner. 
    *  These are single‑step lessons that show you some powerful ways to customize a workflow file. 
    *  actions playground. 
       *  You can set this up to show different workflow structures with some example workflows based on a matrix or one with dependencies. 
       *  as you build out your workflow file on the left, you have a visual representation of your workflow on the right. 
  
  
## Get Started with the Project Repository
1. Clone following repo [github.com/a‑a‑ron/github‑actions‑course‑template](https://github.com/a-a-ron/github-actions-course-template)].
   - This is the template repository that we'll be using to dive more into GitHub Actions. 
   - This template repository will give us a good starting point on a project so we don't have to spend the time creating a project to work off of, which will allow us to focus on working with GitHub actions. 
3. `cd` into our newly created GitHub repository. 
4.  run the Git command `git branch ‑a`. 
    1.  This will give us a list of all branches for this repository. 
   
5.  Change this so this repository will be pointing to a Git repository on your GitHub user account. 
       1.  check out to each branch locally:
           1.  `git checkout add-jest`
           2.  `git checkout team-workflow`
           3. `git checkout master`
6.  We can now run `git branch ‑a`
    1.  We now have these two remote branches as also local branches. 
2.  We can see our remotes by running the Git command `git remote ‑v`. 
   
3.  Create a new GitHub repository that we can push the local copy to. Github‑actions‑course‑template. 
    1.  Enter Description
    2.  Add a new remote to the git repository using command line:
        1.  `git remote set-url origin https://github.com/yelenagouralnik/github-actions-course-templates.git`
        2.   One thing we can do with Git when it comes to remotes is that we can reset a URL of an existing remote instead of removing it and resetting it or just adding a different remote. 
        3.   This will set the previous origin remote to our newly created GitHub repository. 
    4.  So now we can run the Git command git `push ‑u origin master`. 
        1.  there is still only one branch showing on your GitHub remote repository. 
          we only pushed the master branch to our remote origin. We can push other branches when needed


# Adding a Template Workflow file to your new project

![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter3Slide.png)

* CI can help you stick to your team's quality standards by running tests and then reporting the results on GitHub.
* CI tools run builds and tests that are triggered by commits pushed to your project on GitHub. 
* ci will post back to GitHub in the pull request, so it's easy for you and other contributors to see the status of your CI checks. 

![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter3Slide3.png)

> With GitHub Actions, we have the ability to run integration, continuous deployment, and real‑time streaming logs built right into your GitHub repository. 

# Find the bug
We'll use the practice of continuous integration or CI to set up some automated testing to make it easier to discover, diagnose, and then minimize future situations where errors can be merged into our project. 

### Introduce CI to this repository using GitHub Actions 

* This code base is written in Node.js, so we'll want to use a template Node.js workflow instead of the basic default template workflow that we used earlier. 
* navigating to the Actions tab and then searching for the Node.js workflow file. 
* choose the template Node.js workflow option by selecting the Set up this workflow button in the template workflow card. 
* commit this workflow file to a new branch using default name

* Create a pull requested with CI title
  * This pull request will add this workflow to the repo
*  Navigate to the pull request to see CI run 
   *  We have the `on` field, which tells GitHub Actions *when to run*
   *  Jobs Block defines the core components of an action's workflow. 
      *  Workflows are made of jobs, 
      *  template workflow defines a single job with the identifier named build. 
      *  `runs‑on`, and every job needs a specific host machine on which to run. 
      *  A `strategy` creates a build matrix for our jobs, variations of an environment to run each job in using this matrix strategy. 
      *  `step` represents one effect of an automation. A step could be defined as an action or another unit, like printing something to the console. 
      *  An action is a piece of automation written in a way that is compatible with workflows. 
         *  Actions can be written by GitHub, by the open source community, or you can write them yourself. 
         *  In this workflow, we'll be using two actions officially written and supported by GitHub:
            *   action/checkout@v2 and action/setup‑node@v1. 
                *  The `checkout@v2` action is used to ensure our virtual machine has a copy of our code base. 
                *  The checked out code will then be used to run tests against it. 
             * The `setup.node@v1` is used to set up proper versions of Node.js since we'll be performing testing against multiple versions with our matrix strategy. 
             * Workflow can also execute commands, just as you would if you had direct access to the virtual machine. 
               * In the portion of the template workflow, we run some common commands relevant to Node.js projects, like npm install or npm ci to install dependencies and npm run build and npm test to run the chosen tested framework. 
           * The CI will fail, but to demonstrate a point


### Add and Fix Tests for CI

* Source of the error is the npm test command. 
 * The npm test command is looking for a testing framework to run its tests. 
 * Our workflow is looking for a testing library called jest. 
	 * Jest requires unit tests in a directory named test. 

* Now you may be wondering where this information is defined since we didn't mention any of this in our workflow file. 
  * Searching package.json file in the root of this repository, we see that the npx standard and npx jest with the standard environment of jet and the jest dev dependency. 

* To fix our CI builds, we need to add some JavaScript testing with jest.
* To demonstrate:
  * navigate back to command prompt
	- `git checkout add-jest`
  * push up one of those two branches to this remote GitHub repository
	- `git push`
  * merge it into our existing branch. 
  
  * We now have some new changes on this branch that we want to incorporate into our existing patch‑1 branch
  *  Create pull request, ame this pull request "Add jest tests"
  *  add body message "Adding some JavaScript testing to our project".
  *  Now we want to make sure that we change the base branch from master to our branch, which is our username‑patch‑1 branch. 
  * Create another pull request to merge into master We now have one pull request based off of a branch that is its own pull request that is based off of the master branch. 
  
  > We are not going to see any CI checks or workflow logs on this new pull request
     
  * We have added the workflow file in our username‑patch‑1 branch
  * We are requesting to merge this add‑jest branch into the patch-1 branch, but we don't have any of those changes yet on this branch. 
  > This is the power of working in branches. 
  * Our Ci build will fail because one of the tests is wrong
  * let's navigate to the Files changed tab at the top and scroll down to the game.js file in our source folder. 
    *Here we see that "Bananas"for p2 value. 
  * Edit this file by clicking the three dots in the top‑right corner of the file, 
    * select Edit file, and change Bananas to p2. 
* Commit this change to our branch. 
  * navigating back to the pull request conversation tab, we can scroll down to the CI checks and watch them run again. 

### Customize the Workflow File with Multiple Target Environments
In most real‑world projects, teams will have custom development workflows that go beyond what our template has so far. Some of these common features include 
![](https://github.com/yelenagouralnik/GitInfo/blob/master/img/Chapter3Slide5.png)
> We can use GitHub Actions to support following workflow and help automate features into our development process:

* testing against multiple targets 
  * e.g. supported operating systems, different versions of Java or node 
* a dedicated test job so that we can separate out build from test details, 
* access to our build artifacts so that we can deploy them to a target environment, 
* branch protections so that the master branch can't be deleted or inadvertently broken, 
* required reviews so that any pull requests are double‑checked by teammates and given the okay before being merged into master, and 
* obvious approvals

### Example Exercise
* In GitHub repo
  * Navigate back to the Code  
  * Navigate to our workflow file under the .github/workflows folder 
  * Select the node.js.yml file 
    *  click on the pencil icon at the top right of this file. 
    *  Edit the target Node versions and are matrix strategy to only versions 10.x and 12.x.
       *  `node-version: [10.x, 12.x]`
    *  Commit this change by clicking on the green Start commit button
    *  Create a new branch, using the defulat name
    * Ttitle:  Improve CI  body message: Update target Node versions to 10.x and 12.x. 
    * create this pull request. 
* For this project, let's say we want to target a Windows environment for testing. 
  * Let's click on the Files changed tab of our pull request
  * Click on the three dots in the top‑right corner of the file and click on Edit file.
  * Add Windows to the matrix build configuration:
    * `os: [ubuntu-latest, windows-2016]`
    * This will now run our tests on ubuntu‑latest, as well as windows‑2016, and with the Node versions of 10.x and 12.x. 
  * commit these changes to this branch. 
  *  we now have four builds running. Instead of just ubuntu‑latest, we are now running our CI builds on windows‑2016 as well. We are now testing against multiple target environments, which checks off the first item in our custom list of common features. 

## Run Multiple Jobs 


