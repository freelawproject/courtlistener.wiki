CourtListener is built upon a few key pieces of technology that come together to make everything work. Whether you're contributing platform code, web design, etc. it helps to know the easiest ways to run and test the project.

But before we can get into that, we must address...


## Legal Matters

Not surprisingly, we have a lot of legal, and, in particular, intellectual property, lawyers around here. As a result, we endeavor to be a model for other open source projects in how we handle IP contributions and concerns.

We do this in a couple of ways. First, we use a copy-left license for CourtListener, the GNU GPL Affero license. Read the details in the license itself, but the high level is that it's a copy-left license that's designed specifically for the kind of code that's run on servers and isn't distributed to end users (like an app would be, say).

The other thing we do is require a contributor license agreement from any non-employees or non-contractors that contribute code to the project. The first time you make a contribution to any of our repos, a bot will ask you sign the agreement. Please do so. If you have any questions about it, please ask.

On with the show.


# Discussing things

You can use [Github Discussions][ghd] to ask questions and search past ones. We should use this more, but mostly people seem to find their way into our Slack and ask things there. When they do that, the answers to their questions go into a black hole and only ever help the person that asked them. 

If you can, please try to ask questions in the discussions board and if answers are useful, they should go into a wiki page.


## Architecture

The major components of CourtListener are:

 - PostgreSQL - For database storage. We love PostgreSQL.

 - Redis - For in-memory fast storage, caching, task queueing, some stats logging, etc. Everybody loves Redis for a reason. It's great. If you have something small you want to store quickly and kind of durably, it's fantastic.

 - Celery - For running asynchronous tasks. We've been using this for a long time. It causes a lot of annoyance and sometimes has unsolvable bugs, but as of 2019, it's better than any of the competition that we've tried.

 - Judge Pics and Court Seals microservices - These are services we host via S3. They're not complicated. They just give you a photo of a judge or a seal at a given URL.

 - [Doctor][dr] - This is our microservice for document and audio file conversions. Inside the service, we do text extraction, OCR (using tesseract), MP3 enhancements, etc.

 - Elasticsearch - For making things searchable and triggering Search alerts.

 - Python/Django/et al - And their associated bits and pieces.

 - React and HTMX (soon: TailwindCSS, Django Cotton and AlpineJS) - We've tried to use React in some places but the tool we generally reach for is HTMX. However, we're undergoing a comprehensive redesign of the entire front-end, and new templates will use a different stack: TailwindCSS, Django Cotton and AlpineJS. You can read more about this [here](https://github.com/freelawproject/courtlistener/wiki/New-Frontend-Architecture).

> **⚠️ Important:** The new frontend tools (Tailwind, Django Cotton, Alpine.js) **only work in redesigned templates** that extend `new_base.html`. Legacy templates extending `base.html` do not load the required stylesheets or scripts. If you're working on a page that hasn't been migrated yet, use the existing stack (Bootstrap, jQuery, DTL includes). See the [New Frontend Architecture](https://github.com/freelawproject/courtlistener/wiki/New-Frontend-Architecture) page for details.

Here is a visual overview of our products, tools, and data (version as of 5.14.2025):
[overview.pdf](https://github.com/user-attachments/files/20214750/overview.pdf)


### Developer Installation

We use a Docker Compose file to make development easier. Below is the process for getting everything working. If you get stuck, note that we run all tests in GitHub Actions and that there is a complete, automated setup script in `tests.yml` that you can consult.

To set up a development machine, do the following:

1. Create a personal settings file in the `courtlistener` directory. To do that, copy-paste the `.env.example` file to `.env.dev`, and then minimally uncomment these settings:

    - `ALLOWED_HOSTS`: This is needed so tests can pass. You can set it to `localhost` for more security, or set it to `*` if you're on a safe LAN.
    - `SECRET_KEY`: This is a django setting that salts encryption algorithms, among other things. Just set it to something random, if you like.

    That will get you pretty far, but CourtListener does rely on a number of cloud services, as you'll see in the `env.example` file. To make all features work, you'll need to get tokens for these services.

    See [below](#how-settings-work-in-courtlistener) for more information about settings files.

1. Next, create the bridge network that Docker relies on:

       docker network create -d bridge --attachable cl_net_overlay

    This is important so that each service in the compose file can have a hostname.

1. `cd` into `courtlistener/docker/courtlistener`, then launch the server by running:

       docker compose up

    *Docker Desktop for Mac users:* By default, Docker runs with very little memory (2GB), so to run everything properly, you will need to change the default values:

      - Go to Docker Settings/Resources/Advanced
      - Increase Memory to at least 4GB and Swap to 2GB
      - Apply changes and Restart.

1. Generate some dummy data for your database:

       docker exec -it cl-django python /opt/courtlistener/manage.py make_dev_data

    If this does not make an object that you want for your work, you should update it so it does. It's a relatively new tool, and it's growing as we use it.

    If you need specific data from CourtListener (to debug something, say), you can use `clone_from_cl`, which pulls data from the CourtListener API into your dev database.

1. Finally, create a new superuser login by running this command and entering the required information:

       docker exec -it cl-django python /opt/courtlistener/manage.py createsuperuser

*Speed Tip:* If you want your tests and Docker images to go faster, you might be able to run:

    docker compose -f docker-compose.yml -f docker-compose.tmpfs.yml up

*M1 Mac/ARM Tip:* If you run tests on Apple Silicon, you may need to change the selenium image to `image: seleniarm/standalone-chromium:latest` to properly run the tests.

If you do that, you'll run PostgreSQL in memory. That means it'll get wiped out whenever you restart Docker, but it should provide a speed bump. We do this in CI, for example.

So that should be it! You should now be able to access the following URLs:

 - <http://127.0.0.1:8000> - Your dev homepage
 - <http://127.0.0.1:8000/admin/> - The Django admin page (try the super user)
 - 127.0.0.1:5900 - A VNC server to the selenium machine (it doesn't serve HTTP though)

A good next step is to [run the automated test suite](https://github.com/freelawproject/courtlistener/wiki/Automated-tests-on-CourtListener) to verify that your development server is configured correctly.

This project is tested with BrowserStack for manual front-end tests.

### AWS

If you are working on something that needs access to AWS resources, reach out to us. If the use is justified, we will provide you with credentials you'll use to generate your temporary keys.

Export the variables in your console before running compose in your terminal, and then run Docker Compose. The variables will get set into the containers.

```
export AWS_ACCESS_KEY_ID=XXXXXXXXXXXX
export AWS_SECRET_ACCESS_KEY=XXXXXXXXXXXX
export AWS_SESSION_TOKEN=XXXXXXXXXXXX
```


### Problem Solving

1. **It seems like dependencies are missing when I start Docker.**

    Sometimes the code is ahead of the images that the Docker containers (e.g. `cl-django`) were created with. If so, you’ll want to rebuild the image and recreate the container. The sure-fire way is:

       docker compose up -d --build

    But if you know exactly what image you want to address:

       docker compose up -d --build cl-django

2. Add your problem here...


## Ongoing code upgrades you should do when possible

Python and its ecosystem are always evolving. There are a number of best practices that we do to try to keep up:

1. We are gradually adding type hints to our code. It's too difficult to do this all at once, so all new code should be hinted. If you have time while in a file, you should add hints where you can. It may help to enable an error in your IDE for unhinted code.

    After you've added hints, you should add the file or the module to the list of supported modules in lint.yml. A great pull request will add a file or module to lint.yml.

1. We no longer use django fixtures in tests. They are slow and confusing and should be removed when you see them. Instead, they should be replaced with `setupTestData()` and factories. Search the code for examples. New fixtures should be strictly avoided.

1. Wherever possible, we should use `pathlib` instead of `os.path` and friends. It's almost always nicer, and it's worth learning and using it.


## Logs

You can see most of the logs via Docker when you start it. CourtListener also keeps a log in the `cl-django` image that you can tail with:

    docker exec -it cl-django tail -f /var/log/courtlistener/django.log

But usually you won't need to look at these logs.

Production logs are currently only available to a few people, but once we move to Kubernetes, they'll be available to all.

Uncaught exceptions and `logger.error` calls are monitored using Sentry. Some advice on improving Sentry's grouping of events can be found [here](https://github.com/freelawproject/courtlistener/wiki/Customizing-Sentry-issues-via-fingerprinting).

If you want to collect the Sentry event data for debugging purposes, you can access it using the API as explained [here](https://github.com/freelawproject/courtlistener/wiki/Collecting-Sentry-event-data-using-the-API).

## How Settings Work in CourtListener

CourtListener has two kinds of settings: Those that can and should be adjusted by end users and those that are the same for everybody. Ones that can be adjusted have sane, safe defaults that can be overridden by environment variables. Ones that should not be overridden are simply hardcoded until somebody makes the case that they should be adjustable.

For developers (it's different in prod), adjustable settings are configured via a file located at `.env.dev`. Variables set in that file are picked up via the Docker Compose file or a Kubernetes manifest, which passes them to the Docker image running your code. Finally, our django code uses [django-environ][env] to pick up and use those variables.

All defaults — for adjustable and fixed settings alike — can be found in the `cl/settings` directory, where they are organized into a few categories of settings (third-party vs. first-party, django, and misc).

This design comports with [factor three][3] of the 12-factor app guidelines.


## Guidelines for Contributions

If you're using Claude Code, we have a [dedicated workflow page][claude-code] that covers the process end to end.

[claude-code]: https://github.com/freelawproject/courtlistener/wiki/Developing-with-Claude-Code

For the most part, we use [Github flow][flow] to get our work done. Our [BDFL][bdfl] is [@mlissner][me]. For better and/or for worse,
he doesn't care too much about git, provided things get done smoothly and his life is fairly easy. What that means generally is:

1. Nearly everything you do should have an issue associated with it. Assuming your work does, your git branch should be named `$ISSUE_NUMBER-this-describes-the-issue-20251220`. This gives good context to the branch by providing its issue number, a short description of it, and the date it was created (don't use dashes in the date b/c that breaks the Free.law deployment).

    If your change is so small that it doesn't need an issue, name your branch `tweak-fix-descritpion`. For example, a typo fix might be named `tweak-fix-typo`. 

1. Commits should represent a unit of work. In other words, if you're working on a big feature, each commit should be a discrete step along the path of getting that feature ready to land. Bad or experimental work shouldn't be in a commit that you submit as part of a PR, if you can avoid it. Often, you can clean up your commits with an interactive rebase followed by a force push to your branch.

2. After a code review has begun, **do not force push**. If you do, it makes it difficult for the next review to identify your latest changes. It's better to have a messy commit log during review than to force your poor reviewer to look at the entire PR again just to see the one or two lines you changed. After the review is completed, a force push might be used to clean things up, but a squash merge might do it too, and those are easy.

3. Your commit messages should use [the format defined by the Angular.js
project][format]. This is pretty easy if you use [this plugin][format-plugin]
for Intellij/PyCharm/et al.

    Your commits should therefore look something like:

       fix(component): Makes the whatsit do the thingsit

       Some longer explanation might go here, explaining why the whatsit is
       broken and how you fixed it.

       Fixes: #xyz

    We welcome LONG commit messages that could literally double as blog posts. If somebody is looking at the commit in five years, they *want* an essay, not a tweet.

1. PR's that do anything visual (email templates, HTML pages, etc) should include a comment with a screenshot or gif of the visual changes.

1. *KEEP YOUR PR's SMALL*. A good PR should land a specific thing of some sort. It doesn't have to be done — it doesn't even have to work! — but it should be clean, and it should be your best effort at clean *progress*. PRs are both a way of getting your work into the system and a way to *communicate* your work. The latter is more important. 10 small, clean PRs are about 50× better than a monolithic one that is fully functional.

    Say you are developing a system that relies on regexes to do something. Why not submit the regexes (and their tests!) in one PR and the thing that uses those regexes in another? That'd be much easier to review than trying to see the whole thing at once.

1. After you contribute code, it will either go into the Fast or Slow queue. We work in sprints internally, which means that all of our developers commit to their work in two-week bundles. If your code is in the Fast queue, we'll allow it to de-prioritize our work and we'll review it mid-sprint. If it's in the Slow queue, we will not de-prioritize our work, and your review will be slotted into our next sprint (which will start in a week or two). 

    We will tell you if you're in the fast or slow queue when you send in your PR.

4. We use a number of linters to make our code better. Some of these are enforced by Github Actions, and others are not. The easiest way to do your work is to use [pre-commit][pc].

    You should [install pre-commit locally][install-pc] and then you can run it with:

       pre-commit run --all-files

    You might also want to make it run as a git hook by running `pre-commit install` while in the `cl` directory. If you do that, you can make it run automatically every time you do a commit, as a "pre-commit hook" (hence the name).

    However you run it, when you do it'll run a bunch of linters. Unfortunately, `pre-commit` doesn't work well with `mypy`, but that'll need to pass too. More on that below.

    [pc]: https://pre-commit.com/
    [install-pc]: https://adamj.eu/tech/2025/05/07/pre-commit-install-uv/

1. We use the [`ruff`][ruff] code formatter to make sure all our Python code has the same formatting, f-string usage, and sorted imports. This is an automated tool that you *must* run on any code you run before you push it to Github. When you run it, it will reformat your code. We recommend [integrating it into your editor][ruff-ed].

1. We are beginning to use mypy to add type hints to our Python code. New code should include hints, and updates to old code should add hints to the old code. The idea is for our hints to gradually get better and more complete. Our Github Action for mypy is in `lint.yml`, and should be updated to run against any areas that have hints. This just takes a second once mypy is working properly on a file or module.

   Add new file/module to `lint.yml`.

   Run mypy with:

       docker exec cl-django mypy \
          --follow-imports=skip \
          --exclude 'migrations/*' \
          <full filepath (eg., cl/recap/utils.py)> 

    Or you can run it with `uvx`. The first time you do this, it will install mypy temporarily, but it'll be instant on future runs b/c it will use your uv cache: 

        uvx --python 3.13 \
            --with django-stubs mypy 
            --config-file= 
            --follow-imports=skip 
            --ignore-missing-imports

1. We have an editorconfig, an eslint configuration, and a black configuration.
Please use them.

1. We do not yet have a Code of Conduct, but we do have [our employee manual][hr], and we expect all our employees and volunteers to abide by it.

Some of these guidelines are a little sloppy compared with many projects. Those projects have greater quality needs, are popular enough to demand a high bar, and can envision coding techniques as a part of their overall goal. We don't have to lead the industry with our approach, we just need to get good work done. That's the goal here.


### Special notes for special types of code

1. If your PR includes a migration of the DB, we need SQL files for those migrations. See the [migrations page][dbm] for details.


[me]: https://github.com/mlissner
[flow]: https://guides.github.com/introduction/flow/
[bdfl]: https://en.wikipedia.org/wiki/Benevolent_dictator_for_life
[format]: https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#-git-commit-guidelines
[format-plugin]: https://plugins.jetbrains.com/plugin/9861-git-commit-template/
[hr]: https://github.com/freelawproject/hr/blob/main/handbook/handbook.md
[ruff]: https://docs.astral.sh/ruff/
[ruff-ed]: https://docs.astral.sh/ruff/editors/
[dbm]: https://github.com/freelawproject/courtlistener/wiki/Database-migrations

### CI/CD

We use Github Actions to run the full test and linting suite on every push. If the tests fail or your code is not formatted properly according to our linters, your code probably won't get merged.

When code is merged into `main`, we also automatically build and push new docker images, then deploy that code to our kubernetes cluster. If the code has a database migration, it is not deployed without manual review and a re-run of the deploy step after the migration is applied by hand. Deployment to some pods can be skipped [using appropiate labels](https://github.com/freelawproject/courtlistener/wiki/Pull-requests-%60skip%E2%80%90%7Btype%7D%E2%80%90deploy%60-labels) in the PR.

## Production Monitoring

- [ElasticSearch/Kibana][es-kib]
- [Grafana][gr]
  - [Logs][logs]
  - [Metrics][metrics]
  - [SQL Queries][sql]

[es-kib]: https://github.com/freelawproject/courtlistener/wiki/Production-Monitoring#elasticsearchkibana
[gr]: https://github.com/freelawproject/courtlistener/wiki/Production-Monitoring#grafana
[logs]: https://github.com/freelawproject/courtlistener/wiki/Production-Monitoring#logs
[metrics]: https://github.com/freelawproject/courtlistener/wiki/Production-Monitoring#metrics
[sql]: https://github.com/freelawproject/courtlistener/wiki/Production-Monitoring#sql-queries

## Handling an Outage
- [Handling an Outage if Things Are Down](https://github.com/freelawproject/courtlistener/wiki/Handling-an-Outage-if-Things-Are-Down)
- [Re‐index documents in Elasticsearch that failed after an outage](https://github.com/freelawproject/courtlistener/wiki/Re%E2%80%90index-documents-in-Elasticsearch-that-failed-after-an-outage)

[wiki]: https://github.com/freelawproject/courtlistener/wiki/Installing-CourtListener-on-Ubuntu-Linux
[chromedriver]: https://sites.google.com/a/chromium.org/chromedriver/downloads
[django-testing]: https://docs.djangoproject.com/en/1.8/topics/testing/
[hub-cl-testing]: https://hub.docker.com/r/freelawproject/courtlistener-testing/
[hub-flp]: https://hub.docker.com/u/freelawproject/dashboard/
[dr]: https://github.com/freelawproject/doctor/
[env]: https://django-environ.readthedocs.io/en/latest/index.html
[3]: https://12factor.net/config
[ghd]: https://github.com/freelawproject/courtlistener/discussions