__NOTOC__

=Release 0.2=

==Due Date==

Thursday October 31.  See Requirements below for details on what needs to be included in your submission.

==Overview==

This second release is meant to get you contributing to real open source projects, furthering your git, GitHub, and open source experience.

For the month of October, we will be participating in [https://hacktoberfest.digitalocean.com/ Hacktoberfest], a yearly event to encourage new people to get involved in the open source community.

==Learning Goals==

The goal of this second release is to help you gain experience and confidence in contributing to open source projects through direct involvement in a number of real projects.  As a result, you will learn more about what it's like to work within the open source development community.  Finally, you will participate in a global event.

This release will also help you to continue to develop your blogging skills, and practice software planning, estimating, and scheduling, as you work to complete your pull requests each week.

==Hacktoberfest==

Start by registering with your GitHub info on the [https://hacktoberfest.digitalocean.com/ Hacktoberfest web page].

You are then asked to '''complete 4 pull requests''' during October, doing '''1 pull request per week'''.  You will also be required to '''blog each week about your progress''' (see below).

You are expected to progress through your 4 pull requests.  That is, each one should build on the previous one in some way.  You can't, for example, fix 4 spelling mistakes in a single project.  Rather, use each pull request as an opportunity to try something new, and to push yourself a little bit further.

You shouldn't take on huge issues in projects you don't understand, and overwhelm yourself.  But you should challenge yourself to work just outside your current skill and comfort zones.  The goal is to progress in your experience, competence, and confidence.

NOTE: many people "cheat" at Hacktoberfest by creating repositories that are simply lists of words, movie titles, etc and aren't really open source projects.  Please refrain from contributing to these.  Make sure you are picking issues from real open source projects.  If you're not sure, ask your professor.

==Weekly Labs and Blogging==

Each week during October, for the course labs, you will be required to complete '''1 pull request and 1 blog post'''.  This will help you stay on track, and spread your work out during the month.

Your blog posts can include things like:

* Which issue did your work on? Include links
* What was the issue about?
* What did you need to do to prepare the fix?  Was their much setup?
* What did you need to learn in order to make the fix?
* Explain the code for your fix.  How does it work?
* If possible, include some kind of demo of the code before/after the fix (not all issues will lend themselves to this, but if you can, consider using screenshots, etc).
* What research did you do?  Were there aspects of the issue that you found difficult?
* Did you have any interesting interactions with the project maintainers?
* What did you find difficult?  How did you overcome this?

You can [https://blog.humphd.org/observations-on-hacktoberfest-2018/ read a wrap-up post I wrote about Hacktoberfest 2018 here].

==Finding Issues==

Finding good issues takes time, so be patient and leave yourself plenty of time.  Also be aware that there will be thousands of other people contributing to Hacktoberfest, and competing with you for issues.

Here are some links to queries and tools for finding potential issues to work on:

* [https://github.com/search?l=&o=desc&q=label%3Ahacktoberfest+state%3Aopen&s=updated&type=Issues Issues labelled 'Hacktoberfest'] - be aware that there will likely be a lot of competition for these
* [https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+sort%3Acomments-asc+is%3Apublic+label%3A%22good+first+issue%22 Issues labelled 'good first issue'] - sorted by least commented.  Try different ways of sorting them, for example [https://github.com/issues?page=2&q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22+sort%3Acreated-desc by newest]
* [https://up-for-grabs.net/#/ Up For Grabs] - curated list of projects with beginner-friendly issues
* [https://github.com/cutenode/good-first-issue good-first-issue] - command line tool for finding issues, <code>npx good-first-issue feeling-lucky</code>
* [https://help.github.com/en/articles/finding-open-source-projects-on-github Finding Open Source Projects on GitHub] - an article on different ways to search for projects on GitHub

Some other tips when searching for issues on GitHub:

* You can specify the '''user''' field, if you want to limit your search to an organization or company, for example [https://github.com/search?q=is%3Aopen+is%3Aissue+user%3AMicrosoft+label%3A"good+first+issue"&type=Issues <code>user:microsoft</code>] would show only issues belonging to Microsoft repos.
* You can limit to a particular programming language using the '''language''' field, <code>language:python</code>.

==Fixing Your Issues==

When you find an issue that you want to work on, you are encouraged to leave a comment telling the project maintainers.  This will help signal to other developers that you are working on it, and (hopefully) not submit a fix.  Some people don't follow this rule, and submit fixes anyway.

Submit a pull request for your fix, following all guidelines for the project (see their README and CONTRIBUTING docs).  Make sure your pull request is high quality, doesn't touch lines/files that aren't related to your fix, and has proper indenting and code formatting.  Pay attention to small things.

You are expected to make any fixes that your reviewers request in subsequent commits.  Be professional in your communication and the code you submit.

==Getting Help==

At every stage of your work, make sure you ask for help, and get feedback from others in the community by asking questions.  Don't struggle on your own and get stuck, or miss the due date.

Please use [https://seneca-open-source.slack.com Open Source Slack] to help with communication.  If you can't get a maintainer for a repository to respond to your Issues, or give feedback on reviews, you should try and reach out on Slack.  If that doesn't work, consider switching to contribute to another repository.

==Requirements==

You will be graded on the following.  Please make sure you have addressed everything that makes sense below:

* Four proper Pull Requests completed on time (one per week)
** Clear progression in your work (i.e., you did more than fix 4 spelling mistakes)
** Professional and respectful interactions in your issue with maintainers, good communication in issues and pull requests.
** Pull Requests should reference the Issue Number in its description (e.g., "Fixes #7: Add feature to do ..."), and include sufficient information about changes you made
** All work is done on a new branch (e.g., if you are fixing Issue 123, use issue-123 as your branch name)
** Proper code to fix your Issues
** Code follows style of the original repository author(s)
** All review comments have been addressed, and subsequent commits have been added to correct any problems.  Ideally your Pull Request is merged.
* Blog Posts for all Pull Requests
** Discussion of the changes you made.  What was your process?  What did you learn?  What would you do differently next time, or what worked and you would do again?
** Link to the Issues you filed, and discuss the bug/problem/addition you wanted to address.
** Link to the Pull Requests you created, and discuss the fix.
** Link to the Pull Requests you reviewed, and discuss what you did and found.
** Discussion of what you did to address your review comments.

==Submission==

When you have completed all the requirements above, please add a section below following the given template, including all necessary links:

<hr>
===[https://github.com/MusaBajwa @MusaBajwa] - Musawar Bajwa===
====Issues====
* #1: https://github.com/Math-Computing-Society-MCS/Algorithms/issues/12
* #2: https://github.com/Swap76/Learn-JavaScript/issues/58
* #3: https://github.com/MadhavJivrajani/proJect-HaasiL/issues/2
* #4: https://github.com/Swap76/Learn-JavaScript/issues/270

====Pull Requests====
* #1: https://github.com/Math-Computing-Society-MCS/Algorithms/pull/17
* #2: https://github.com/Swap76/Learn-JavaScript/pull/63
* #3: https://github.com/MadhavJivrajani/proJect-HaasiL/pull/4
* #4: https://github.com/Swap76/Learn-JavaScript/pull/274

====Blog Posts====
* #1: https://musawarbajwa.wordpress.com/2019/10/07/lab-4/
* #2: https://musawarbajwa.wordpress.com/2019/10/15/0-2-release/
* #3: https://musawarbajwa.wordpress.com/2019/10/28/my-third-pr/
* #4: https://wordpress.com/block-editor/post/musawarbajwa.wordpress.com/72
<hr>


<hr>
===https://github.com/nazneennahar @nazneennahar] - Nazneen Nahar===
====Issues====
* #1: https://github.com/vinitshahdeo/Email-Signature-Template/issues/1#
* #2: https://github.com/sabamosleh/DataStructureExamples/issues/4
* #3: https://github.com/ShivangiSingh17/Java-Jet/pull/168
* #4: https://github.com/vinitshahdeo/inspirational-quotes/issues/4

====Pull Requests====
* #1: https://github.com/vinitshahdeo/Email-Signature-Template/pull/16
* #2: https://github.com/sabamosleh/DataStructureExamples/pull/15
* #3: https://github.com/ShivangiSingh17/Java-Jet/pull/179
* #4:  https://github.com/vinitshahdeo/inspirational-quotes/pull/536

====Blog Posts====
* #1: https://inspirationalnation.wordpress.com/2019/10/06/hacktoberfest-part1/
* #2: https://inspirationalnation.wordpress.com/2019/10/14/hacktoberfest-part2/
* #3: https://inspirationalnation.wordpress.com/2019/10/21/hacktober-part-3/
* #4: https://inspirationalnation.wordpress.com/2019/10/21/hacktoberfest-part-4/
<hr>

===[https://github.com/vitokhangnguyen @vitokhangnguyen] - Ngoc Nam Khang Nguyen===
====Issues====
* #1: https://github.com/coogie/whatismyviewport/issues/23
* #2: https://github.com/Haider8/tmessage/issues/14
* #3: https://github.com/utkuufuk/budget-cli/issues/9
* #4: https://github.com/Haider8/tmessage/issues/11

====Pull Requests====
* #1: https://github.com/coogie/whatismyviewport/pull/31
* #2: https://github.com/Haider8/tmessage/pull/29
* #3: https://github.com/utkuufuk/budget-cli/pull/10
* #4: https://github.com/Haider8/tmessage/pull/50

====Blog Posts====
* #1: https://khangnguyenopensource.blogspot.com/2019/09/release-02a-good-first-issue-make-web.html
* #2: https://khangnguyenopensource.blogspot.com/2019/10/release-02b-js-vs-py-fianlly-learning.html
* #3: https://khangnguyenopensource.blogspot.com/2019/10/release-02c-another-project-with-python.html
* #4: https://khangnguyenopensource.blogspot.com/2019/10/release-02d-ongoing-but-final-issue.html
<hr>

===[https://github.com/robertbegna @robertbegna] - Robert Begna===
====Issues====
* #1: https://github.com/akshat157/meditate-app/issues/3
* #2: https://github.com/sudipt1999/Weather-report-app/issues/4
* #3: https://github.com/uvic-aero/onboard-computer/issues/24
* #4: https://github.com/swsnu/swpp2019-team16/issues/58
====Pull Requests====
* #1: https://github.com/akshat157/meditate-app/pull/10
* #2: https://github.com/sudipt1999/Weather-report-app/pull/14
* #3: https://github.com/uvic-aero/onboard-computer/pull/26
* #4: https://github.com/swsnu/swpp2019-team16/pull/61/files

====Blog Posts====
* #1: https://robertbegnatechblog.wordpress.com/2019/10/01/release-0-2-week-1/
* #2: https://robertbegnatechblog.wordpress.com/2019/10/09/hacktoberfest-week2/
* #3: https://robertbegnatechblog.wordpress.com/2019/10/26/hacktoberfest-week3-working-with-python/
* #4: https://robertbegnatechblog.wordpress.com/2019/10/31/release-0-2/



<hr>

===[https://github.com/Silvyre @Silvyre] - Rafael Ungar===
====Issues====
# https://github.com/layer5io/layer5/issues/191
# https://github.com/layer5io/layer5/issues/65
# https://github.com/Comcast/RestfulHttpsProxy/issues/5
# https://github.com/xtermjs/xterm.js/issues/1686
====Pull Requests====
# https://github.com/layer5io/layer5/pull/192
# https://github.com/layer5io/layer5/pull/209
# https://github.com/Comcast/RestfulHttpsProxy/pull/11
# https://github.com/xtermjs/xterm.js/pull/2526

====Blog Posts====
# https://raungar.wordpress.com/2019/10/02/hacktoberfest-2019-documenting-my-first-ever-hacktoberfest-contribution/
# https://raungar.wordpress.com/2019/10/12/hacktoberfest-2019-is-heating-up/
# https://raungar.wordpress.com/2019/10/28/hacktoberfest-2019-the-pr-that-almost-didnt-happen/
# https://raungar.wordpress.com/2019/10/31/hacktoberfest-2019-the-final-stretch/
<hr>

=== [https://github.com/eekbatani @EEkbatani]- Ehsan Ekbatani===
====Issues====
* 1.  https://github.com/arduosoft/RawCMS/issues/84
* 2.  https://github.com/Arcaster42/rhymus/issues/14
* 3.  https://github.com/Arcaster42/rhymus/issues/33
* 4.  https://github.com/husseinfahmy/Lifestyle-Ecommerce-Website/issues/1

====Pull Requests====
* 1.  https://github.com/arduosoft/RawCMS/pull/85
* 2.  https://github.com/Arcaster42/rhymus/pull/32
* 3.  https://github.com/Arcaster42/rhymus/pull/34
* 4. https://github.com/husseinfahmy/Lifestyle-Ecommerce-Website/pull/3

====Blog Posts====
*1. https://eekbatani.blogspot.com/2019/10/hacktoberfest-pull-request-1-rawcms.html
*2. https://eekbatani.blogspot.com/2019/10/hacktoberfest-pull-request-2-rhymus.html
*3. https://eekbatani.blogspot.com/2019/10/hacktoberfest-pull-request-3-improving.html
*4. https://eekbatani.blogspot.com/2019/10/hacktoberfest-pull-request-4-fixing-ui.html
<hr>

=== [https://github.com/RyanWils @RyanWils]- Ryan Wilson===
====Issues====
* #1: https://github.com/CivicDataLab/civicdatalab.github.io/issues/31
* #2: https://github.com/ron9817/tic_tac_toe-Game/issues/1
* #3: https://github.com/darkreader/darkreader/issues/1623
* #4: https://github.com/mattwright42/Password-Checker/issues/1
====Pull Requests====
* #1: https://github.com/CivicDataLab/civicdatalab.github.io/pull/33
* #2: https://github.com/ron9817/tic_tac_toe-Game/pull/2
* #3: https://github.com/darkreader/darkreader/pull/1638
* #4: https://github.com/mattwright42/Password-Checker/pull/2
====Blog Posts====
* #1: https://medium.com/@rwilson31/contribution-1-for-hacktoberfest-bc9790996dcf
* #2: https://medium.com/@rwilson31/contribution-2-for-hacktoberfest-8dc287212ec0
* #3: https://medium.com/@rwilson31/contribution-3-for-hacktoberfest-13e56867b20c
* #4: https://medium.com/@rwilson31/end-of-hacktoberfest-b86bc5a1a1f4
* #5: https://medium.com/@rwilson31/summary-of-hacktoberfest-47742da02d07

<hr>

===[https://github.com/drwm-base @drwm-base] - David Medeiros===
====Issues====
* #1 https://github.com/pacdiv/regex.guide/issues/40
* #2 https://github.com/brittanyrw/emojipages/issues/32
* #3 https://github.com/plexis-js/plexis/issues/75
* #4 https://github.com/openclimatefix/website/issues/11
* #5 https://github.com/openclimatefix/website/issues/24
====Pull Requests====
* #1 https://github.com/pacdiv/regex.guide/pull/48
* #2 https://github.com/brittanyrw/emojipages/pull/283
* #3 https://github.com/plexis-js/plexis/pull/89
* #4 https://github.com/openclimatefix/website/pull/27
====Blog Posts====
* #1 https://discoveropensource.blogspot.com/2019/10/gatsby-and-regex-my-first-pull-request.html
* #2 https://discoveropensource.blogspot.com/2019/10/emojipages-challenges-of-user-interfaces.html
* #3 https://discoveropensource.blogspot.com/2019/10/plexis-open-source-community-project.html
* #4 https://discoveropensource.blogspot.com/2019/10/openclimatefix-and-opengraph.html
<hr>

===[https://github.com/SiwenFeng @SiwenFeng] - Siwen Feng===
====Issues====
* #1: https://github.com/muhammederdem/vue-interactive-paycard/issues/13
* #2: https://github.com/prateekkalra/guess-game/issues/44
* #3: https://github.com/rakeshweb7776/rentVue/issues/1
* #4: https://github.com/Polymer/shop/issues/231

====Pull Requests====
* #1: https://github.com/muhammederdem/vue-interactive-paycard/pull/12
* #2: https://github.com/prateekkalra/guess-game/pull/45
* #3: https://github.com/rakeshweb7776/rentVue/pull/2
* #4: https://github.com/Polymer/shop/pull/232

====Blog Posts====
* #1: https://fengsiwen.blogspot.com/2019/10/hacktoberfest-my-1st.html
* #2: https://fengsiwen.blogspot.com/2019/10/hacktoberfest-my-2nd.html
* #3: https://fengsiwen.blogspot.com/2019/10/hacktoberfest-my-3rd.html
* #4: https://fengsiwen.blogspot.com/2019/10/hacktoberfest-my-4th.html
<hr>

===[https://github.com/KarlaChen @KarlaChen] - Minyi Chen===
====Issues====
* #1 https://github.com/codeformuenster/opendataday/issues/20
* #2 https://github.com/pypa/twine/issues/501
* #3 https://github.com/cybersemics/em-proto/issues/111
* #4 https://github.com/cybersemics/em-proto/issues/106
====Pull Requests====
* #1 https://github.com/codeformuenster/opendataday/pull/21
* #2 https://github.com/pypa/twine/pull/503
* #3 https://github.com/cybersemics/em-proto/pull/113
* #4 https://github.com/cybersemics/em-proto/pull/123
====Blog Posts====
* #1 https://karlachen.blogspot.com/2019/10/1st-pull-request-for-hacktoberfest.html
* #2 https://karlachen.blogspot.com/2019/10/2nd-pull-request-for-hacktoberfest.html
* #3 https://karlachen.blogspot.com/2019/10/3rd-pull-request-for-hacktoberfest.html
* #4 https://karlachen.blogspot.com/2019/10/the-last-pr-for-hacktoberfest.html
<hr>

===[https://github.com/smilegodly @smilegodly] - Matthew Clifford===
====Issues====
* #1 https://github.com/curiousrohan/ramapi/issues/2
* #2 https://github.com/ethereum/web3.py/issues/1429#issuecomment-538608791
* #3 https://github.com/microsoft/vscode/issues/66141
* #4 https://github.com/microsoft/vscode/issues/83623
====Pull Requests====
* #1 https://github.com/curiousrohan/ramapi/pull/1
* #2 https://github.com/ethereum/web3.py/pull/1470
* #3 https://github.com/microsoft/vscode/pull/82904
* #4 https://github.com/microsoft/vscode/pull/83617
====Blog Posts====
* #1 https://awesomeresponsibility.wordpress.com/2019/10/04/first-pull-request-of-hacktoberfest/
* #2 https://awesomeresponsibility.wordpress.com/2019/10/12/pull-request-to-ethereums-web3-py/
* #3 https://awesomeresponsibility.wordpress.com/2019/10/20/pr-to-microsoft-vscode/
* #4 https://awesomeresponsibility.wordpress.com/2019/10/31/final-pr-of-hacktoberfest/
<hr>

===[https://github.com/hansal7014 @hansal7014] - Hansal Bachkaniwala===
====Issues====
* #1 https://github.com/jest-community/jest-extended/issues/117
* #2 https://github.com/gitthermal/thermal/issues/3568
* #3 https://github.com/codelab-fun/codelab/issues/1136
* #4 https://github.com/openclimatefix/website/issues/8
* #5 https://github.com/deltachat/deltachat-desktop/issues/1083
====Pull Requests====
* #1 https://github.com/jest-community/jest-extended/pull/229
* #2 https://github.com/gitthermal/thermal/pull/3583
* #3 Issued fix by another contributer's pull request.
* #4 https://github.com/openclimatefix/website/pull/13
* #5 https://github.com/deltachat/deltachat-desktop/pull/1090
====Blog Posts====
* #1 https://medium.com/@hansal7014/contributing-to-jest-extended-7c3b1c380e29
* #2 https://medium.com/@hansal7014/contributing-to-thermal-8ec9bd3ac94
* #3 https://medium.com/@hansal7014/contributing-to-codelab-aedf10986c9d
* #4 https://medium.com/@hansal7014/contributing-to-open-climate-fix-4adcc195f799
* #5 https://medium.com/@hansal7014/contributing-to-delta-chat-5bf9483d80be
<hr>

===[https://github.com/jerryshueh @jerryshueh] - Cheng-Tuo Shueh===
====Issues====
* #1 https://github.com/HackeSta/atom-icons/issues/12
* #2 https://github.com/ZoranPandovski/design-patterns/issues/261
* #3 https://github.com/vichitr/HacktoberfestForBeginners/issues/6
* #4 https://github.com/vichitr/HacktoberfestForBeginners/issues/3
====Pull Requests====
* #1 https://github.com/HackeSta/atom-icons/pull/38
* #2 https://github.com/ZoranPandovski/design-patterns/pull/273
* #3 https://github.com/vichitr/HacktoberfestForBeginners/pull/171
* #4 https://github.com/vichitr/HacktoberfestForBeginners/pull/266
====Blog Posts====
* #1 https://osstudent.blogspot.com/2019/10/as-mentioned-in-my-last-blog-post-i-am.html
* #2 https://osstudent.blogspot.com/2019/10/dps-909-release-02-hacktoberfest-week-2.html
* #3 https://osstudent.blogspot.com/2019/10/dps-909-release-02-hacktoberfest-week-3.html
* #4 https://osstudent.blogspot.com/2019/10/dps-909-release-02-hacktoberfest-week-3_26.html

<hr>

===[https://github.com/brucremo @brucremo] - Bruno Alexander Cremonese de Morais===
====Issues====
* #1 https://github.com/MasterKN48/MERN-Stack-Login-Methods/issues/4
* #2 https://github.com/IsaacMorris1980/UWP-App-Launcher/issues/6
* #3 https://github.com/MasterKN48/MERN-Stack-Login-Methods/issues/2
* #4 https://github.com/alfg/opendrinks/issues/633
====Pull Requests====
* #1 https://github.com/MasterKN48/MERN-Stack-Login-Methods/pull/6
* #2 https://github.com/IsaacMorris1980/UWP-App-Launcher/pull/39
* #3 https://github.com/MasterKN48/MERN-Stack-Login-Methods/pull/11
* #4 https://github.com/alfg/opendrinks/pull/681
====Blog Posts====
* #1 https://bacmme.blogspot.com/2019/10/my-first-pull-request-hacktoberfest.html
* #2 https://bacmme.blogspot.com/2019/10/hacktoberfest-2-uwp-app-launcher.html
* #3 https://bacmme.blogspot.com/2019/10/mern-logins-my-2nd-contribution.html
* #4 https://bacmme.blogspot.com/2019/10/hacktoberfest-4-opendrinks.html

<hr>
===[https://github.com/jordanhui19 @jordanhui19] - Jordan Hui===
====Issues====
* https://github.com/Half-Shot/matrix-appservice-discord/issues/558
* https://github.com/hamzaolak/fast-read/issues/16
* https://github.com/Zarel/Pokemon-Showdown-Client/issues/1384
* https://github.com/beumerr/quaco/issues/4 / https://github.com/Zarel/Pokemon-Showdown-Client/issues/1384
====Pull Requests====
* https://github.com/Half-Shot/matrix-appservice-discord/pull/560
* https://github.com/hamzaolak/fast-read/pull/18
* https://github.com/Zarel/Pokemon-Showdown-Client/pull/1385
* https://github.com/beumerr/quaco/pull/18 / https://github.com/Zarel/Pokemon-Showdown-Client/pull/1385
====Blog Posts====
* https://jhuiosd600.blogspot.com/2019/10/first-contribution-of-hacktoberfest.html
* https://jhuiosd600.blogspot.com/2019/10/second-contribution-of-hacktoberfest.html
* https://jhuiosd600.blogspot.com/2019/10/week-3-of-hacktoberfest.html
* https://jhuiosd600.blogspot.com/2019/11/final-week-of-hacktoberfest.html
<hr>

===[https://github.com/jrdnlx @jrdnlx] - Jordan Sie===
====Issues====
* https://github.com/digitalbootcamp-paul/soup-recipe/issues/1
* https://github.com/a3qz/hag/issues/72
* https://github.com/developercirclesmks/all-about-makassar/issues/8
* https://github.com/FAForever/faf-voting/issues/5
====Pull Requests====
* https://github.com/digitalbootcamp-paul/soup-recipe/pull/5
* https://github.com/a3qz/hag/pull/106
* https://github.com/developercirclesmks/all-about-makassar/pull/26
* https://github.com/FAForever/faf-voting/pull/12
====Blog Posts====
* https://jrdnlxopensource.blogspot.com/2019/10/hacktoberfest-2019-issue-1.html
* https://jrdnlxopensource.blogspot.com/2019/10/hacktoberfest-2019-issue-2.html
* https://jrdnlxopensource.blogspot.com/2019/10/hacktoberfest-issue-3.html
* https://jrdnlxopensource.blogspot.com/2019/10/hacktoberfest-2019-issue-4.html
<hr>

===[https://github.com/varshannagarajan @varshannagarajan] - Varshan Nagarajan===
====Issues====
* https://github.com/CivicDataLab/civicdatalab.github.io/issues/30
* https://github.com/cadeyrn/enterprise-policy-generator/issues/108
* https://github.com/cadeyrn/enterprise-policy-generator/issues/111
* https://github.com/microsoft/accessibility-insights-web/issues/1219
====Pull Requests====
* https://github.com/CivicDataLab/civicdatalab.github.io/pull/34 
* https://github.com/cadeyrn/enterprise-policy-generator/pull/110
* https://github.com/cadeyrn/enterprise-policy-generator/pull/113
* https://github.com/microsoft/accessibility-insights-web/pull/1606

====Blog Posts====
* https://varshannagarajan.wordpress.com/2019/10/04/release-0-2-1-hacktober-beings/
* https://varshannagarajan.wordpress.com/2019/10/14/release-0-2-2-assistance/
* https://varshannagarajan.wordpress.com/2019/10/31/release-0-2-3-continuation/
* https://varshannagarajan.wordpress.com/2019/10/31/release-0-2-4-accessibility/
<hr>

===[https://github.com/neilong31 @neilong31] - Neil Ong===
====Issues====
* https://github.com/BlythMeister/Fitbit-Overview-Face/issues/25
* https://github.com/a3qz/hag/issues/92
* https://github.com/a3qz/hag/issues/107
* https://github.com/istio-ecosystem/authservice/issues/45
====Pull Requests====
* https://github.com/BlythMeister/Fitbit-Overview-Face/pull/26.
* https://github.com/a3qz/hag/pull/105
* https://github.com/a3qz/hag/pull/118
* https://github.com/istio-ecosystem/authservice/pull/46
====Blog Posts====
* https://neilong31.wordpress.com/2019/10/04/first-issue-hacktober-fest/
* https://neilong31.wordpress.com/2019/10/13/2nd-issue-hacktober-fest/
* https://neilong31.wordpress.com/2019/10/19/3rd-issue-hacktober-fest/
* https://neilong31.wordpress.com/2019/10/28/hacktober-fest-the-end/
<hr>

===[https://github.com/Grommers00 @Grommers00] - James Inkster===
====Issues====
* #1 https://github.com/earthiverse/picknic/issues/15
* #2 https://github.com/microsoft/calculator/issues/505
* #3 https://github.com/utkuufuk/budget-cli/issues/12
* #4 https://github.com/Haider8/tmessage/issues/36
====Pull Requests====
* #1 https://github.com/earthiverse/picknic/pull/16
* #2 https://github.com/microsoft/calculator/pull/710
* #3 https://github.com/utkuufuk/budget-cli/pull/13
* #4 https://github.com/Haider8/tmessage/pull/49

====Blog Posts====
* #1 https://grommers.wordpress.com/2019/10/04/git-up-and-do-one/
* #2 https://grommers.wordpress.com/2019/10/12/an-enviromental-git/
* #3 https://grommers.wordpress.com/2019/10/18/git-a-good-friend/
* #4 https://grommers.wordpress.com/2019/10/25/fail-and-git-up-again/
<hr>

===[https://github.com/jatinAroraGit @JatinAroraGit] - Jatin Arora===
====Issues====
* 1: https://github.com/edgi-govdata-archiving/web-monitoring-ui/issues/407
* 2: https://github.com/edgi-govdata-archiving/web-monitoring-ui/issues/411 
* 3: https://github.com/codelab-fun/codelab/issues/1033 
* 4: https://github.com/inuyasha82/chrome_parameters/issues/13
====Pull Requests====
* 1: https://github.com/edgi-govdata-archiving/web-monitoring-ui/pull/414
* 2: https://github.com/edgi-govdata-archiving/web-monitoring-ui/pull/421
* 3: https://github.com/codelab-fun/codelab/pull/1163
* 4: https://github.com/inuyasha82/chrome_parameters/pull/67
====Blog Posts====
* 1: https://jatinoopensource.wordpress.com/2019/10/01/lab-4-first-pull-request/
* 2: https://jatinoopensource.wordpress.com/2019/10/04/lab-5-the-second-pull-request/#more-149
* 3: https://jatinoopensource.wordpress.com/2019/10/18/lab-6-third-pr/
* 4: https://jatinoopensource.wordpress.com/2019/10/25/lab-7-final-pull-request/

<hr>

===[https://github.com/agarcia-caicedo @Agarcia-Caicedo] - Ana Garcia===
====Issues====
* 1. https://github.com/coogie/whatismyviewport/issues/22
* 2. https://github.com/AlbericoD/live-stream-tools/issues/11
* 3. https://github.com/microsoft/react-native-windows/issues/3014
* 4. https://github.com/categulario/csvsc-rs/issues/6

====Pull Requests====
* 1. https://github.com/coogie/whatismyviewport/pull/35
* 2. https://github.com/AlbericoD/live-stream-tools/pull/27
* 3. https://github.com/microsoft/react-native-windows/pull/3466
* 4. https://github.com/categulario/csvsc-rs/pull/9

====Blog Posts====
* 1. https://semortea.wordpress.com/2019/10/04/27-days-left-1-issue-down/
* 2. https://semortea.wordpress.com/2019/10/12/colocando-meu-espanhol-a-prova-translating-documentation/
* 3a. https://semortea.wordpress.com/2019/10/19/contributing-to-react-native/
* 4. https://semortea.wordpress.com/2019/11/04/a-comedy-of-errors/

<hr>

===[https://github.com/ImmutableBox @Paul-Luu] - Paul Luu===
====Issues====
* #1 https://github.com/ThierryJutras/MazeProject/issues/3
* #2 https://github.com/saguins/saltyGacha/issues/5
* #3 https://github.com/sagar-jadhav/dhwani/issues/9
* #4 https://github.com/bernardosulzbach/dungeon/issues/118
====Pull Requests====
* #1 https://github.com/ThierryJutras/MazeProject/pull/5
* #2 https://github.com/saguins/saltyGacha/pull/10
* #3 https://github.com/sagar-jadhav/dhwani/pull/15
* #4 https://github.com/bernardosulzbach/dungeon/pull/418
====Blog Posts====
* #1 https://paulopensourceblog.wordpress.com/2019/10/04/my-first-contribution-in-github/
* #2 https://paulopensourceblog.wordpress.com/2019/10/10/second-pull-request-for-hacktoberfest/
* #3 https://paulopensourceblog.wordpress.com/2019/10/17/third-pull-request-for-hacktoberfest/
* #4 https://paulopensourceblog.wordpress.com/2019/10/30/another-pull-request-for-hacktoberfest/
<hr>
===[https://github.com/c3ho @Calvin-Ho] - Calvin Ho===
====Issues====
# https://github.com/edgi-govdata-archiving/web-monitoring-versionista-scraper/issues/162
# https://github.com/FreezingMoon/AncientBeast/issues/851
# https://github.com/FreezingMoon/AncientBeast/issues/1553
# https://github.com/ushahidi/platform/issues/2383

====Pull Requests====
# https://github.com/edgi-govdata-archiving/web-monitoring-versionista-scraper/pull/245
# https://github.com/FreezingMoon/AncientBeast/pull/1552
# https://github.com/FreezingMoon/AncientBeast/pull/1555
# https://github.com/ushahidi/platform-client/pull/1353

====Blog Posts====
# https://c3ho.blogspot.com/2019/10/release-02-first-issue.html
# https://c3ho.blogspot.com/2019/10/release-02-second-issue.html
# https://c3ho.blogspot.com/2019/10/release-02-third-issue.html
# https://c3ho.blogspot.com/2019/10/relase-03-fourth-issue.html
<hr>

===[https://github.com/MeisterRed @MeisterRed] - Timothy Morris===
====Issues====
# https://github.com/C-Anirudh/chuck/issues/1
# https://github.com/sitture/commit-status/issues/17
# https://github.com/brittanyrw/emojipages/issues/275
# https://github.com/bhaumikmistry/open-connect-art/issues/33
====Pull Requests====
# https://github.com/C-Anirudh/chuck/pull/8
# https://github.com/sitture/commit-status/pull/19
# https://github.com/brittanyrw/emojipages/pull/299
# https://github.com/bhaumikmistry/open-connect-art/pull/105
====Blog Posts====
# https://medium.com/@tjmorris56/hacktoberfest-week-1-first-steps-2e9e1d75c03
# https://medium.com/@tjmorris56/hacktoberfest-week-2-hunger-for-issues-887a253a57b2
# https://medium.com/@tjmorris56/hacktoberfest-week-3-just-a-small-pull-request-f2df6bbb2cd8
# https://medium.com/@tjmorris56/hacktoberfest-week-4-finale-64f5b64ee4f6

<hr>

===[https://github.com/cindyledev @cindyledev] - Cindy Le===
====Issues====
* #1 https://github.com/vardhanapoorv/Open-Source-Contribution-Made-Easy/issues/5
* #2 https://github.com/KingFruit85/DND-Randomised-Character-Creator-Refactor/issues/6
* #3 https://github.com/s-Hale/BuildTravelCards/issues/116
* #4 https://github.com/facebook/create-react-app/issues/7886
====Pull Requests====
* #1 https://github.com/vardhanapoorv/Open-Source-Contribution-Made-Easy/pull/33
* #2 https://github.com/KingFruit85/DND-Randomised-Character-Creator-Refactor/pull/45
* #3 https://github.com/s-Hale/BuildTravelCards/pull/133
* #4 https://github.com/facebook/create-react-app/pull/7887
====Blog Posts====
* #1 https://cindyledev.wordpress.com/2019/10/04/osd-600-lab-4-make-cards-responsive-in-vue/
* #2 https://cindyledev.wordpress.com/2019/10/15/osd-600-pr-2-found-a-dnd-repo/
* #3 https://cindyledev.wordpress.com/2019/10/25/osd-600-pr-3-many-attempts-were-made/
* #4 https://cindyledev.wordpress.com/2019/10/25/osd-600-pr4-react/
* Wrapping up https://cindyledev.wordpress.com/2019/10/31/hacktoberfest-conclusions/

<hr>

===[https://github.com/Reza-Rajabi @Rare] - Reza Rajabi===
====Issues====
* #1: https://github.com/Thuva4/Algorithms/issues/609
* #2: https://github.com/aki237/ligo/issues/18
* #3: https://github.com/calda/WatchKitTimePicker/issues/2
* #4: https://github.com/wordpress-mobile/WordPress-iOS/issues/11394
====Pull Requests====
* #1: https://github.com/Thuva4/Algorithms/pull/659
* #2: https://github.com/aki237/ligo/pull/22
* #3: https://github.com/calda/WatchKitTimePicker/pull/3
* #4: https://github.com/wordpress-mobile/WordPress-iOS/pull/12780
====Blog Posts====
* #1: https://opensourcebrowsing.blogspot.com/2019/10/my-first-pull-request-for-hacktoberfest.html
* #2: https://opensourcebrowsing.blogspot.com/2019/10/challenging-hacktoberfest-hacktoberfest.html
* #3: https://opensourcebrowsing.blogspot.com/2019/10/i-love-open-source-i-remember-when-i.html
* #4: https://opensourcebrowsing.blogspot.com/2019/10/hello-open-source-during-october-i-have.html

<hr>

===[https://github.com/manekenpix @manekenpix] - Josue Quilon Barrios===
====Issues====
* #1: https://github.com/Seneca-CDOT/ostep-dashboard/issues/89
* #2: https://github.com/ihhub/penguinV/issues/451
* #3: https://github.com/Seneca-CDOT/ostep-dashboard/issues/92
* #4: https://github.com/Huluti/ImCompressor/issues/24
====Pull Requests====
* #1: https://github.com/Seneca-CDOT/ostep-dashboard/pull/99
* #2: https://github.com/ihhub/penguinV/pull/562
* #3: https://github.com/Seneca-CDOT/ostep-dashboard/pull/100
* #4: https://github.com/Huluti/ImCompressor/pull/29
====Blog Posts====
* #1: https://whataboutopensource.blogspot.com/2019/10/hacktoberfest-good-first-issue.html
* #2: https://whataboutopensource.blogspot.com/2019/10/hacktoberfest-enhancement.html
* #3: https://whataboutopensource.blogspot.com/2019/10/hacktoberfest-wip.html
* #4: https://whataboutopensource.blogspot.com/2019/10/hacktoberfest-documentation.html
<hr>

===[https://github.com/wajeehsheikh @wajeehsheikh] - Wajeeh Sheikh===
====Issues====
* #1: https://github.com/stevenpersia/ultimate-cheatsheet/issues/1
* #2: https://github.com/Arcaster42/rhymus/issues/14
* #3: https://github.com/NiallEccles/Hacktoberfest-animations/issues/9
* #4: https://github.com/varlevi/the_shade_generator/issues/12
====Pull Requests====
* #1: https://github.com/stevenpersia/ultimate-cheatsheet/pull/2
* #2: https://github.com/Arcaster42/rhymus/pull/38
* #3: https://github.com/NiallEccles/Hacktoberfest-animations/pull/206
* #4: https://github.com/varlevi/the_shade_generator/pull/17
====Blog Posts====
* #1: https://opensourcebywajeehsheikh.blogspot.com/2019/10/1st-hacktober-fest-contribution.html
* #2: https://opensourcebywajeehsheikh.blogspot.com/2019/10/second-and-third-hacktober-contribution.html
* #3: https://opensourcebywajeehsheikh.blogspot.com/2019/10/second-and-third-hacktober-contribution.html
* #4: https://opensourcebywajeehsheikh.blogspot.com/2019/10/goodbye-hacktoberfest2019.html

<hr>

===[https://github.com/lozinska @lozinska] - Krystyna Lopez===
====Issues====
* #1: https://github.com/NiallEccles/Hacktoberfest-animations/issues/9
* #2: https://github.com/WordPress/gutenberg/issues/7378
* #3: https://github.com/WordPress/gutenberg/issues/16437
* #4: https://github.com/microsoft/STL/issues/218

====Pull Requests====
* #1: https://github.com/NiallEccles/Hacktoberfest-animations/pull/115
* #2: https://github.com/WordPress/gutenberg/pull/17893
* #3: https://github.com/WordPress/gutenberg/pull/18033
* #4: https://github.com/microsoft/STL/pull/219

====Blog Posts====
* #1: https://klopez8.blogspot.com/2019/10/hacktoberfest-issue-1-pull-request-1.html
* #2: https://klopez8.blogspot.com/2019/10/hacktoberfest-issue-2-pull-requesrt-2.html
* #3: https://klopez8.blogspot.com/2019/10/hacktoberfest-issue3-pr3.html
* #4: https://klopez8.blogspot.com/2019/10/hacktoberfest-issue-4-pull-request-4.html
<hr>

===[https://github.com/Sbaah @Sbaah] - Sefa Baah - Acheamphour===
====Issues====
* #1:  https://github.com/brittanyrw/emojipages/issues/132
* #2:  https://github.com/viniciuskneves/ichbineinekartoffel.de/issues/3
* #3:  https://github.com/eventzimmer/site/issues/25
* #4:  https://github.com/wasthishelpful/barista/issues/11
====Pull Requests====
* #1: https://github.com/brittanyrw/emojipages/pull/173
* #2: https://github.com/viniciuskneves/ichbineinekartoffel.de/pull/16
* #3: https://github.com/eventzimmer/site/pull/48
* #4: https://github.com/wasthishelpful/barista/pull/29
====Blog Posts====
* #1: https://dps909fall2019.blogspot.com/2019/10/hacktoberfest-pull-request-1.html
* #2: https://dps909fall2019.blogspot.com/2019/10/hacktoberfest-pull-request-2.html
* #3: https://dps909fall2019.blogspot.com/2019/10/hacktoberfest-pull-request-3.html
* #4: https://dps909fall2019.blogspot.com/2019/10/hacktoberfest-pull-request-4-creating.html
<hr>

===[https://github.com/aprilllllllll @April] - WingTungLau===
====Issues====
* #1:  https://github.com/wlto/shopping-cart/issues/3
* #2:  https://github.com/Dark-Theme-Only/ds-algo/issues/6
* #3:  https://github.com/CivicDataLab/civicdatalab.github.io/issues/36
* #4:  https://github.com/Whatchamazog/Site/issues/13
====Pull Requests====
* #1: https://github.com/wlto/shopping-cart/pull/4
* #2: https://github.com/Dark-Theme-Only/ds-algo/pull/57
* #3: https://github.com/CivicDataLab/civicdatalab.github.io/pull/37
* #4: https://github.com/Whatchamazog/Site/pull/14
====Blog Posts====
* #1: https://aprilprogrammer.blogspot.com/2019/10/hacktoberfest-first-issues.html
* #2: https://aprilprogrammer.blogspot.com/2019/10/hacktoberfest-second-issues.html
* #3: https://aprilprogrammer.blogspot.com/2019/10/hacktoberfest-third-issues.html
* #4: https://aprilprogrammer.blogspot.com/2019/10/hacktoberfest-fourth-issues.html
<hr>

===[https://github.com/dbeigi @dbeigi] - Daniel Beigi===
====Issues====
* #1:  https://github.com/draperlaboratory/cbat_tools/issues/79
* #2:  https://github.com/benhalverson/react-budget-app/issues/101
* #3:  https://github.com/thamara/time-to-leave/issues/59
* #4:  https://github.com/Arcaster42/rhymus/issues/42
====Pull Requests====
* #1:  https://github.com/draperlaboratory/cbat_tools/pull/80
* #2:  https://github.com/benhalverson/react-budget-app/pull/107
* #3:  https://github.com/thamara/time-to-leave/pull/78
* #4:  https://github.com/Arcaster42/rhymus/pull/47
====Blog Posts====
* #1:  https://danwithopensource.blogspot.com/2019/10/first-week-of-hacktoberfest.html
* #2:  https://danwithopensource.blogspot.com/2019/10/material-design.html
* #3:  https://danwithopensource.blogspot.com/2019/10/time-to-leave-application.html
* #4:  https://danwithopensource.blogspot.com/2019/10/rhymus-application.html
<hr>

===[https://github.com/mpark86 @mpark86] - Minuk Park===
====Issues====
* #1:  https://github.com/mayukh18/BlindChat/issues/7
* #2:  https://github.com/cdnjs/new-website/issues/277
* #3:  https://github.com/nodejs/node/issues/30068
* #4:  https://github.com/nodejs/node/issues/30185
====Pull Requests====
* #1: https://github.com/mayukh18/BlindChat/pull/39
* #2: https://github.com/cdnjs/new-website/pull/304
* #3: https://github.com/nodejs/node/pull/30069
* #4: https://github.com/nodejs/node/pull/30186
====Blog Posts====
* #1: https://minukpark.wordpress.com/2019/10/05/hacktoberfest-2019-pr-1/
* #2: https://minukpark.wordpress.com/2019/10/14/hacktoberfest-2019-pr-2/
* #3: https://minukpark.wordpress.com/2019/10/24/hacktoberfest-2019-pr-3/
* #4: https://minukpark.wordpress.com/2019/10/31/hacktoberfest-2019-pr-4/
<hr>

===[https://github.com/evlnyng @evlnyng] - Evelyn Yeung===
====Issues====
* #1: https://github.com/Techtonica/curriculum/issues/916
* #2: https://github.com/spenserblack/github-stats-rs/issues/4
* #3: https://github.com/nasa-gibs/worldview/issues/2299
* #4: https://github.com/codythegreat/dss/issues/30
====Pull Requests====
* #1: https://github.com/Techtonica/curriculum/pull/979
* #2: https://github.com/spenserblack/github-stats-rs/pull/12
* #3: https://github.com/nasa-gibs/worldview/pull/2315
* #4: https://github.com/codythegreat/dss/pull/31
====Blog Posts====
* #1: https://evlnyng.tumblr.com/post/188140716228/hacktoberfest-week-1-techtonica
* #2: https://evlnyng.tumblr.com/post/188417890853/late-hacktoberfest-week-2-github-stats
* #3: https://evlnyng.tumblr.com/post/188462748268/hacktoberfest-week-3-worldview
* #4: https://evlnyng.tumblr.com/post/188733645233/hacktoberfest-week-4-dead-simple-slides

<hr>
===[https://github.com/miggs125 @miggs125] - Miguel Roncancio===
====Issues====
* #1:  https://github.com/salesforce/tough-cookie/issues/160
* #2:  https://github.com/firefox-devtools/profiler/issues/1251
* #3:  https://github.com/xtermjs/xterm.js/issues/2456
* #4:  https://github.com/xtermjs/xterm.js/issues/2325
====Pull Requests====
* #1: https://github.com/salesforce/tough-cookie/pull/173
* #2: https://github.com/firefox-devtools/profiler/pull/2277
* #3: https://github.com/xtermjs/xterm.js/pull/2491
* #4: https://github.com/xtermjs/xterm.js/pull/2520
====Blog Posts====
* #1: https://techblob167557444.wordpress.com/2019/10/05/adding-a-feature-to-tough-cookie/
* #2: https://techblob167557444.wordpress.com/2019/10/20/contributing-to-the-firefox-profiler/
* #3: https://techblob167557444.wordpress.com/2019/10/21/contributing-to-xterm-js/
* #4: https://techblob167557444.wordpress.com/2019/10/28/another-day-another-pr/
* #5: https://techblob167557444.wordpress.com/2019/11/01/reflecting-on-hacktoberfest/

<hr>
<hr>

===[https://github.com/UltimaBGD @ultimabgd] - Brett Dennis===
====Issues====
* #1:  https://github.com/DDDEastMidlandsLimited/dddem-blog/issues/8
* #2:  https://github.com/OpenRCT2/OpenRCT2/issues/9113
* #3:  https://github.com/wdsrocha/genetic-algorithm-tsp/issues/2 and https://github.com/wdsrocha/genetic-algorithm-tsp/issues/1
* #4:  https://github.com/smartprocure/contexture-react/issues/347
====Pull Requests====
* #1: https://github.com/DDDEastMidlandsLimited/dddem-blog/pull/14
* #2: https://github.com/OpenRCT2/OpenRCT2/pull/10070
* #3: https://github.com/wdsrocha/genetic-algorithm-tsp/pull/6
* #4: https://github.com/smartprocure/contexture-react/pull/348
====Blog Posts====
* #1: https://ultimaopensource.wordpress.com/2019/10/05/hacktoberfest-week-1/
* #2: https://ultimaopensource.wordpress.com/2019/10/12/hacktoberfest-week-2/
* #3: https://ultimaopensource.wordpress.com/2019/10/19/hacktoberfest-week-3/
* #4: https://ultimaopensource.wordpress.com/2019/10/30/hacktoberfest-week-4/
<hr>

<hr>

===[https://github.com/Cadesh @Cadesh] - Andre Rosa===
====Issues====
* #1: https://github.com/WIU-Computer-Science-Association/typyboi/issues/5
* #2: https://github.com/KingFruit85/DND-Randomised-Character-Creator-Refactor/issues/34
* #3: https://github.com/OsProgramadores/op-website-hugo/issues/369
* #4: https://github.com/noyoshi/summary/issues/2
====Pull Requests====
* #1: https://github.com/WIU-Computer-Science-Association/typyboi/pull/8
* #2: https://github.com/KingFruit85/DND-Randomised-Character-Creator-Refactor/pull/44
* #3: https://github.com/OsProgramadores/op-website-hugo/pull/391
* #4: https://github.com/noyoshi/summary/pull/5
====Blog Posts====
* #1: https://medium.com/@andrewvrosa/hacktoberfest-01-a-python-game-d1ca0d2515c9
* #2: https://medium.com/@andrewvrosa/hacktoberfest-02-fix-the-program-to-be-able-to-fix-the-issue-c24513821c85
* #3: https://medium.com/@andrewvrosa/hacktoberfest-03-more-python-and-automatic-tests-of-pr-b7a473953a62?sk=4d83d79c8e682c18699013f9028fdf63
* #4: https://medium.com/@andrewvrosa/hacktoberfest-04-last-pr-and-final-thoughts-38b890e61e92?sk=b0225e9e4fc30c190dda1115e4f24f51
<hr>
<hr>
===[https://github.com/cagomezr @cagomezr] - Carlos Antonio Gomez===
====Issues====
* #1 https://github.com/OSWeekends/eventpoints-backend/issues/43
* #2 https://github.com/chrisdesilva/pickup/issues/24
* #3 https://github.com/krzysztofrewak/bjcp-ui/issues/1
* #4 https://github.com/JakePartusch/fantasy-tools/issues/120

====Pull Requests====
* #1 https://github.com/OSWeekends/eventpoints-backend/pull/47
#1.1 https://github.com/OSWeekends/eventpoints-backend/pull/55/
* #2 https://github.com/chrisdesilva/pickup/pull/47
* #3 https://github.com/krzysztofrewak/bjcp-ui/pull/2
* #4 https://github.com/JakePartusch/fantasy-tools/pull/121

====Blog Posts====
* #1 https://cagomezr.wordpress.com/2019/10/06/documentation-languages-and-gitpull-request/
* #2 https://cagomezr.wordpress.com/2019/10/10/of-programming-and-issues-you-dont-expect/
* #3 https://cagomezr.wordpress.com/2019/10/24/responsive-designs-metas-and-tailwind/
* #4 https://cagomezr.wordpress.com/2019/10/29/64/

<hr>

===[https://github.com/shmooey @Shmooey] - Hayley McIldoon===
====Issues====
* #1: https://github.com/home-assistant/home-assistant-polymer/issues/3801
* #2: https://github.com/home-assistant/home-assistant-polymer/issues/3824
* #3: https://github.com/home-assistant/home-assistant-polymer/issues/3617
* #4: https://github.com/home-assistant/home-assistant/issues/27004
* #5: https://github.com/home-assistant/home-assistant/issues/27001
====Pull Requests====
* #1: Issue already fixed
* #2: https://github.com/home-assistant/home-assistant-polymer/pull/3967
* #3: https://github.com/home-assistant/home-assistant-polymer/pull/3968
* #4: https://github.com/home-assistant/home-assistant/pull/28161
* #5: https://github.com/home-assistant/home-assistant/pull/28190
====Blog Posts====
* #1: https://hmcildoon.wordpress.com/2019/10/05/to-the-punch/
* #2: https://hmcildoon.wordpress.com/2019/10/12/hacktoberfest-week-2/ (PR #2/3)
* #3: https://hmcildoon.wordpress.com/2019/10/19/hacktoberfest-week-3/
* #4: https://hmcildoon.wordpress.com/2019/10/31/final-thoughts-on-hacktoberfest/
<hr>

===[https://github.com/zufishanali @zufishanali] - Zufishan Ali===
====Issues====
* #1: https://github.com/PowerShell/xWebAdministration/issues/448
* #2: https://github.com/google/coding-with-chrome/issues/224
* #3: https://github.com/Arcaster42/rhymus/issues/14
* #4: https://github.com/mozilla/hubs/issues/1482
====Pull Requests====
* #1: https://github.com/PowerShell/xWebAdministration/pull/523
* #2: https://github.com/google/coding-with-chrome/pull/246
* #3: https://github.com/Arcaster42/rhymus/pull/46
* #4: https://github.com/mozilla/hubs/pull/1874
====Blog Posts====
* #1: https://medium.com/@ali.zufishan/hacktoberfest-week-1-5096e4d2c69d
* #2: https://medium.com/@ali.zufishan/hacktoberfest-pull-request-2-7e9e232e3eaf
* #3: https://medium.com/@ali.zufishan/hacktoberfest-pull-request-3-e5384818ee3b
* #4: https://medium.com/@ali.zufishan/hacktoberfest-pull-request-4-482ad6eb2380
* #5: https://medium.com/@ali.zufishan/reflecting-on-hacktoberfest-2019-721124a54795
<hr>

===[https://github.com/jpjjulie @jpjjulie] - Julie Philip James===
====Issues====
* #1: https://github.com/uvic-aero/dt-client/issues/24
* #2: https://github.com/WordPress/gutenberg/issues/7378
* #3: https://github.com/instacart/Snacks/issues/371
* #4: https://github.com/microsoft/STL/issues/200

====Pull Requests====
* #1: https://github.com/uvic-aero/dt-client/pull/25
* #2: https://github.com/WordPress/gutenberg/pull/17915
* #3: https://github.com/instacart/Snacks/pull/379
* #4: https://github.com/microsoft/STL/pull/221

====Blog Posts====
* #1: https://juliephilipjames.wordpress.com/2019/10/06/my-first-pull-request-for-hacktoberfest/
* #2: https://juliephilipjames.wordpress.com/2019/10/14/my-second-pull-request-for-hacktoberfest/
* #3: https://juliephilipjames.wordpress.com/2019/10/21/my-third-pull-request-for-hacktoberfest/
* #4: https://juliephilipjames.wordpress.com/2019/10/28/my-fourth-pull-request-for-hacktoberfest/
<hr>

===[https://github.com/cryolis @cryolis] - Igor Naperkovskiy===
====Issues====
* #1: https://github.com/CodeClubPh/codeclubph/issues/7
* #2: https://github.com/Noelierx/GameHer/issues/7
* #3: https://github.com/andrewnester/fulllungs/issues/25
* #4: https://github.com/Swap76/Learn-JavaScript/issues/255
====Pull Requests====
* #1: https://github.com/CodeClubPh/codeclubph/pull/16
* #2: https://github.com/Noelierx/GameHer/pull/40
* #3: https://github.com/andrewnester/fulllungs/pull/26
* #4: https://github.com/Swap76/Learn-JavaScript/pull/293
====Blog Posts====
* #1: https://sentech849662565.wordpress.com/2019/10/06/firs-contribution-for-octoberfest/
* #2: https://sentech849662565.wordpress.com/2019/10/19/second-pr-for-hacktoberfest/
* #3: https://sentech849662565.wordpress.com/2019/10/29/thisr-pr-for-hacktoberfest/
* #4: https://sentech849662565.wordpress.com/2019/10/29/fourth-pr-for-hacktoberfest/
<hr>

===[https://github.com/giatuongtran9 @giatuongtran9] - Gia Tuong Tran===
===Issues===
* #1: https://github.com/Thuva4/Algorithms/issues/608
* #2: https://github.com/Thuva4/Algorithms/issues/603
* #3: https://github.com/10secondsofcode/10secondsofcode/issues/32
* #4: https://github.com/10secondsofcode/10secondsofcode/issues/51
===Pull Requests===
* #1: https://github.com/Thuva4/Algorithms/pull/667
* #2: https://github.com/Thuva4/Algorithms/pull/698
* #3: https://github.com/10secondsofcode/10secondsofcode/pull/57
* #4: https://github.com/10secondsofcode/10secondsofcode/pull/58
===Blog Posts===
* #1: https://giatuongtran.wordpress.com/2019/10/07/first-pull-request-for-hacktoberfest/
* #2: https://giatuongtran.wordpress.com/2019/10/13/second-week-of-hacktoberfest/
* #3: https://giatuongtran.wordpress.com/2019/10/20/third-pull-request-of-hacktoberfest/
* #4: https://giatuongtran.wordpress.com/2019/10/30/last-pull-request-of-hacktoberfest/
<hr>

===[https://github.com/RyanMarzec @RyanMarzec] - Ryan Marzec===
====Issues====
* #1 https://github.com/beumerr/quaco/issues/6
* #2 https://github.com/josharsh/InTalks/issues/3
* #3 https://github.com/project-travel-mate/Travel-Mate/issues/737
* #4 https://github.com/project-travel-mate/Travel-Mate/issues/780
====Pull Requests====
* #1 https://github.com/beumerr/quaco/pull/17
* #2 https://github.com/josharsh/InTalks/pull/14
* #3 https://github.com/project-travel-mate/Travel-Mate/pull/778
* #4 https://github.com/project-travel-mate/Travel-Mate/pull/789
====Blog Posts====
* #1 https://marss64.wordpress.com/2019/10/07/open-source-release-02/
* #2 https://marss64.wordpress.com/2019/10/20/open-source-release-02-feature-request/
* #3 https://marss64.wordpress.com/2019/10/29/open-source-release-02-beat-me-to-it/
* #4 https://marss64.wordpress.com/2019/10/29/open-source-release-02-update-project-consistency/
* Recap: https://marss64.wordpress.com/2019/10/29/hacktoberfest-recap/
<hr>

===[https://github.com/ragnarokatz @FluffiestBunny] - Bowei Yao===
====Issues====
* #1: https://github.com/eric-s-s/bind_json_error_handlers/issues/2
* #2: https://github.com/NIteshx2/UltimateSecurityCam/issues/4
* #3: https://github.com/mayankshah1607/node-boiler/issues/5
* #4: https://github.com/typicode/json-server/issues/1025
====Pull Requests====
* #1: https://github.com/eric-s-s/bind_json_error_handlers/pull/7
* #2: https://github.com/NIteshx2/UltimateSecurityCam/pull/21
* #3: https://github.com/mayankshah1607/node-boiler/pull/11
* #4: https://github.com/typicode/json-server/pull/1041
====Blog Posts====
* #1: https://ragnarokatz.wordpress.com/2019/10/07/first-official-pull-request-into-the-open-source-world/
* #2: https://ragnarokatz.wordpress.com/2019/10/09/more-issue-hunting/
* #3: https://ragnarokatz.wordpress.com/2019/10/16/issue-pull-request-3/
* #4: https://ragnarokatz.wordpress.com/2019/10/27/the-final-issue-pr/
<hr>

===[https://github.com/s-arika @s-arika] - Sarika Hanif===
====Issues====
* #1: https://github.com/sbackus/LudumDare45/issues/19
* #2: https://github.com/n15g/badger/issues/10
* #3: https://github.com/n15g/badger/issues/17
* #4: https://github.com/thamara/time-to-leave/issues/70
====Pull Requests====
* #1: https://github.com/sbackus/LudumDare45/pull/33
* #2: https://github.com/n15g/badger/pull/11
* #3: https://github.com/n15g/badger/pull/18
* #4: https://github.com/thamara/time-to-leave/pull/117
====Blog Posts====
* #1: https://medium.com/@shanif5/first-contribution-to-hacktoberfest-1d4f8c0d33c0
* #2: https://medium.com/@shanif5/hacktoberfest-part-2-b382f65dc619
* #3: https://medium.com/@shanif5/hacktoberfest-part-3-31a7b76cc662
* #4: https://medium.com/@shanif5/last-pr-for-hacktoberfest-40e16a802427
* #5: https://medium.com/@shanif5/hacktoberfest-recap-32b16c934c1a
<hr>

===[https://github.com/haichuan0424 @haichuan0424] - Haichuan He===
====Issues====
* #1: https://github.com/lbryio/lbry-wunderbot/issues/261
* #2: https://github.com/Tubaleviao/tuba.work/issues/1
* #3: https://github.com/zero-to-mastery/Santafied/issues/591
* #4: https://github.com/cybersemics/em-proto/issues/102

====Pull Requests====
* #1: https://github.com/lbryio/lbry-wunderbot/pull/263
* #2: https://github.com/Tubaleviao/tuba.work/pull/9
* #3: https://github.com/zero-to-mastery/Santafied/pull/602
* #4: https://github.com/cybersemics/em-proto/pull/126

====Blog Posts====
* #1: https://medium.com/@haichuan0424/first-pull-request-for-hacktoberfest-fa54ca5e9316
* #2: https://medium.com/@haichuan0424/hacktoberfest-second-pull-request-d5295cd02ba5
* #3: https://medium.com/@haichuan0424/hacktoberfest-third-pull-request-6ef7a19e508c
* #4: https://medium.com/@haichuan0424/hacktoberfest-last-pull-request-2b55ad27d0d8
<hr>

===[https://github.com/kartik-budhiraja @kartik-budhiraja] - Kartik Budhiraja===
====Issues====
* #1: https://github.com/facebook/create-react-app/issues/7519
* #2: https://github.com/amaurymartiny/shoot-i-smoke/issues/280
* #3: https://github.com/amaurymartiny/shoot-i-smoke/issues/236
* #4: https://github.com/xlayers/xlayers/issues/327
====Pull Requests====
* #1: https://github.com/facebook/create-react-app/pull/7816
* #2: https://github.com/amaurymartiny/shoot-i-smoke/pull/281
* #3: https://github.com/amaurymartiny/shoot-i-smoke/pull/292
* #4: https://github.com/xlayers/xlayers/pull/332
====Blog Posts====
* #1: https://kartikopensource.wordpress.com/2019/10/21/hacktoberfest-pr1/
* #2: https://kartikopensource.wordpress.com/2019/10/21/hacktoberfest-pr2/
* #3: https://kartikopensource.wordpress.com/2019/10/21/hacktoberfest-pr3/
* #4: https://kartikopensource.wordpress.com/2019/10/21/hacktoberfest-pr4/

<hr>


===[https://github.com/izhuravlev @izhuravlev] - Ilya Zhuravlev===
====Issues====
* #1: https://github.com/vmck/acs-interface/issues/22
* #2: https://github.com/logaretm/vue-use-web/issues/25
* #3: https://github.com/Tyresius92/my-outstanding-balance/issues/27
* #4: https://github.com/knitcodemonkey/hexagon-quilt-map/issues/6
====Pull Requests====
* #1: https://github.com/vmck/acs-interface/pull/23
* #2: https://github.com/logaretm/vue-use-web/pull/26
* #3: https://github.com/Tyresius92/my-outstanding-balance/pull/30
* #4: https://github.com/knitcodemonkey/hexagon-quilt-map/pull/12
====Blog Posts====
* #1: https://medium.com/@ilya.zhurik/vmchecker-8e9abe4b5d63
* #2:
* #3:
* #4:
<hr>

===[https://github.com/PavanKKamra @PavanKKamra] - Pavan Kamra===
====Issues====
* #1: https://github.com/bhaumikmistry/open-connect-art/issues/19
* #2: https://github.com/miniam/Algorithms-and-dataStructures/issues/3
* #3: https://github.com/pyropyro78/AdminDrop/issues/2
* #4: https://github.com/meetKazuki/EventsAPI/issues/7
* #5: https://github.com/thebishaldeb/Instances/issues/4
====Pull Requests====
* #1: https://github.com/bhaumikmistry/open-connect-art/pull/21
* #2: https://github.com/miniam/Algorithms-and-dataStructures/pull/10
* #3: https://github.com/pyropyro78/AdminDrop/pull/3
* #4: https://github.com/meetKazuki/EventsAPI/pull/9
* #5: https://github.com/thebishaldeb/Instances/pull/10
====Blog Posts====
* #1: https://pavankamra.blogspot.com/2019/10/release-02-week-1.html
* #2: https://pavankamra.blogspot.com/2019/10/release-02-week-2.html
* #3: https://pavankamra.blogspot.com/2019/10/release-02-week-3.html
* #4: https://pavankamra.blogspot.com/2019/11/release-02-week-4.html 
<hr>

===[https://github.com/birtony @birtony] - Anton Biriukov===
====Issues====
* #1: https://github.com/EBWiki/EBWiki/issues/3206
* #2: https://github.com/mozilla/web-ext/issues/1335
* #3: https://github.com/bitcoin/bitcoin/issues/17294
* #4: https://github.com/ethereum/solidity/issues/7578
* #5: https://github.com/athenahacks/application-portal/issues/5
* #6: https://github.com/AnyCordova/EAL/issues/1
* #7: https://github.com/simo1209/PhotoDesigner/issues/3
* #8: https://github.com/izhuravlev/z-Note/issues/5

====Pull Requests====
* #1: https://github.com/EBWiki/EBWiki/pull/3208
* #2: https://github.com/mozilla/web-ext/pull/1741
* #3: https://github.com/bitcoin/bitcoin/pull/17305
* #4: Coming as soon as the decision on the issue is made by the group of contributors
* #5: Requested additional details from the author, waiting for a response
* #6: https://github.com/AnyCordova/EAL/pull/2
* #7: https://github.com/simo1209/PhotoDesigner/pull/4
* #8: https://github.com/izhuravlev/z-Note/pull/6

====Blog Posts====
* #1: https://medium.com/@birtony/open-source-contributions-with-no-limits-94eaee172a28
* #2: https://medium.com/@birtony/how-to-start-contributing-to-mozilla-d2465e189a87
* #3: https://medium.com/@birtony/hacktoberfest-vol-2-contributing-to-mozilla-e5a87d9c17ad
<hr>

===[https://github.com/ODAVING @ODAVING] - Sina Lahsaee===
====Issues====
* #1: https://github.com/angular/angular/issues/32948
* #2: https://github.com/CrowdHailer/elixir-on-docker/issues/7
* #3: https://github.com/vichitr/HacktoberfestForBeginners/issues/6
* #4: https://github.com/vichitr/HacktoberfestForBeginners/issues/3

====Pull Requests====
* #1: https://github.com/angular/angular/pull/32971
* #2: https://github.com/CrowdHailer/elixir-on-docker/pull/20
* #3: https://github.com/vichitr/HacktoberfestForBeginners/pull/169
* #4: https://github.com/vichitr/HacktoberfestForBeginners/pull/277
====Blog Posts====
* #1: https://opensourceprojects19.blogspot.com/2019/10/hacktober-first.html
* #2: https://opensourceprojects19.blogspot.com/2019/10/hacktober-second.html
* #3: https://opensourceprojects19.blogspot.com/2019/10/hacktober-third.html
* #4: https://opensourceprojects19.blogspot.com/2019/10/hacktoween.html
<hr>

===[https://github.com/MSKUYBEDA @MSKUYBEDA] - Mykola Skuybeda===
====Issues====
* #1: https://github.com/w3c-ccg/did-resolution/pull/49
* #2: https://github.com/mkarulina/morse_decoder/issues/1
* #3: https://github.com/btzr-io/Villain/issues/182
* #4: https://github.com/Dolg0ff/EveryCoin_React/issues/2
====Pull Requests====
* #1: https://github.com/w3c-ccg/did-resolution/pull/49
* #2: https://github.com/mkarulina/morse_decoder/pull/2#event-2746267196
* #3: https://github.com/btzr-io/Villain/pull/191
* #4: https://github.com/Dolg0ff/EveryCoin_React/pull/3
====Blog Posts====
* #1: https://nicksopensource.wordpress.com/2019/10/25/hacktoberfest-issue1/
* #2: https://nicksopensource.wordpress.com/2019/10/28/hacktoberfest-issue2/
* #3: https://nicksopensource.wordpress.com/2019/10/29/hactoberfest-issue-3/
* #4: https://nicksopensource.wordpress.com/2019/10/30/hactoberfest-issue-4-and-results/
<hr>

===[https://github.com/jayson528 @Jayson] - Jayson Sherry===
====Issues====
* #1: https://github.com/AgaKhanFoundation/WCF-iOS/issues/241
* #2: https://github.com/latortuga/canvasgo/issues/8
* #3: https://github.com/latortuga/canvasgo/issues/9
* #4: https://github.com/jpsim/CardsAgainst/issues/16
====Pull Requests====
* #1: https://github.com/AgaKhanFoundation/WCF-iOS/pull/258
* #2: https://github.com/latortuga/canvasgo/pull/18
* #3: https://github.com/latortuga/canvasgo/pull/19
* #4: https://github.com/jpsim/CardsAgainst/pull/17
====Blog Posts====
* #1: https://mlforiphone.blogspot.com/2019/10/fixing-issiues.html
* #2: https://mlforiphone.blogspot.com/2019/10/stepping-up-pr-game.html
* #3: https://mlforiphone.blogspot.com/2019/10/pull-requests-continued.html
* #4: https://mlforiphone.blogspot.com/2019/10/finding-issues-by-accident.html
* #5: https://mlforiphone.blogspot.com/2019/11/hacktoberfest-is-officalially-over.html
<hr>

===[https://github.com/ThomasLuu00 @ThomasLuu00] - Thomas Luu===
====Issues====
* #1: https://github.com/varshit97/Draw-Paint-with-arrow-keys/issues/1
* #2: https://github.com/RuyiLi/image-splitter/issues/1
* #3: https://github.com/pagermon/pagermon/issues/318
* #4: https://github.com/btzr-io/Villain/issues/119
====Pull Requests====
* #1: https://github.com/varshit97/Draw-Paint-with-arrow-keys/pull/8
* #2: https://github.com/RuyiLi/image-splitter/pull/2
* #3: https://github.com/pagermon/pagermon/pull/339
* #4: https://github.com/btzr-io/Villain/pull/128
====Blog Posts====
* #1: https://thomasopensourceblog.wordpress.com/2019/10/05/hacktoberfest-first-attempt-at-a-pr/
* #2: https://thomasopensourceblog.wordpress.com/2019/10/12/hacktoberfest-taking-a-step-back/
* #3: https://thomasopensourceblog.wordpress.com/2019/10/21/hacktoberfest-revisiting-angular/
* #4: https://thomasopensourceblog.wordpress.com/2019/10/29/hacktoberfest-final-stretch/
<hr>

===[https://github.com/sukhbeersingh @SukhbeerSingh] - Sukhbeer Singh Dhillon===
====Issues====
* #1: https://github.com/cobrateam/splinter/issues/712
* #2: https://github.com/openclimatefix/website/issues/14
* #3: https://github.com/pypa/bandersnatch/issues/325
* #4: https://github.com/openclimatefix/website/issues/6
====Pull Requests====
* #1: https://github.com/cobrateam/splinter/pull/723
* #2: https://github.com/openclimatefix/website/pull/25
* #3: https://github.com/pypa/bandersnatch/pull/338
* #4: https://github.com/openclimatefix/website/pull/26
====Blog Posts====
* #1: https://medium.com/@sukhbeerdhillon305/the-reign-of-hacking-commencer-9bc6ae8400ac
* #2: https://medium.com/@sukhbeerdhillon305/a-story-of-failure-and-learning-24a4e766d1e9
* #3: https://medium.com/@sukhbeerdhillon305/second-request-please-reconsider-ca16a4835ff8
* #4: https://medium.com/@sukhbeerdhillon305/le-fin-hactoberfest-55ad6542e6c6

<hr>

===[https://github.com/Manan311 @Manan311] - Manan Patel===
====Issues====
* #1: https://github.com/EduardoNunes5/TicTacToe/issues/3
* #2: https://github.com/cherryWood55/Quiz-Game/issues/31
* #3: https://github.com/Math-Computing-Society-MCS/Algorithms/issues/12
* #4: https://github.com/Math-Computing-Society-MCS/Algorithms/issues/24

====Pull Requests====
* #1: https://github.com/EduardoNunes5/TicTacToe/pull/4
* #2: https://github.com/cherryWood55/Quiz-Game/pull/34
* #3: https://github.com/Math-Computing-Society-MCS/Algorithms/pull/23
* #4: https://github.com/Math-Computing-Society-MCS/Algorithms/pull/25

====Blog Posts====
* #1: https://manan-patels-blog.blogspot.com/2019/09/hacktoberfest-2019.html
<hr>

===[https://github.com/lucacataldo @lucacataldo] - Luca Cataldo===
====Issues====
* #1: https://github.com/navcoin/navcoin-org/issues/250
* #2: https://github.com/Sayan-dev/Pig-Game/issues/1
* #3: https://github.com/aeschli/vscode-css-formatter/issues/15
* #4: https://github.com/mozilla-lockwise/lockwise-android/issues/1035

====Pull Requests====
* #1: https://github.com/navcoin/navcoin-org/pull/251
* #2: https://github.com/Sayan-dev/Pig-Game/pull/2
* #3: https://github.com/aeschli/vscode-css-formatter/pull/16
* #4: https://github.com/mozilla-lockwise/lockwise-android/pull/1036

====Blog Posts====
* #1: http://blog.cataldo.ca/index.php/2019/10/16/hacktoberfest-1st-pr/
* #2: http://blog.cataldo.ca/index.php/2019/10/18/hacktoberfest-2nd-pr/
* #3: http://blog.cataldo.ca/index.php/2019/10/30/hacktoberfest-3/
* #4: http://blog.cataldo.ca/index.php/2019/10/31/hacktoberfest-4/

<hr>

===[https://github.com/asyam1 @asyam1] - Adith Syam===
====Issues====
* #1: https://github.com/Helvijs-t2t/SpeedTyping/issues/1

====Pull Requests====
* #1: https://github.com/Helvijs-t2t/SpeedTyping/pull/9

====Blog Posts====
* #1: https://adithsyam2.blogspot.com/2019/10/first-pr-it-was-kinda-hard-for-me-to.html

<hr>

{| class="wikitable"
! @GitHubName
! Issues
! Pull Requests
! Blog Posts
|-

|[https://github.com/jerryshueh @jerryshueh] - Cheng-Tuo Shueh===

|#1 https://github.com/HackeSta/atom-icons/issues/12 <br> #2 https://github.com/ZoranPandovski/design-patterns/issues/261 <br> #3 https://github.com/vichitr/HacktoberfestForBeginners/issues/6 <br> #4 https://github.com/vichitr/HacktoberfestForBeginners/issues/3
|#1 https://github.com/HackeSta/atom-icons/pull/38 <br> #2 https://github.com/ZoranPandovski/design-patterns/pull/273 <br> #3 https://github.com/vichitr/HacktoberfestForBeginners/pull/171 <br> #4 https://github.com/vichitr/HacktoberfestForBeginners/pull/266
|#1 https://osstudent.blogspot.com/2019/10/as-mentioned-in-my-last-blog-post-i-am.html <br> #2 https://osstudent.blogspot.com/2019/10/dps-909-release-02-hacktoberfest-week-2.html <br> #3 https://osstudent.blogspot.com/2019/10/dps-909-release-02-hacktoberfest-week-3.html <br> #4 https://osstudent.blogspot.com/2019/10/dps-909-release-02-hacktoberfest-week-3_26.html
|-

|https://github.com/brucremo @brucremo] - Bruno Alexander Cremonese de Morais===

|https://github.com/MasterKN48/MERN-Stack-Login-Methods/issues/4
|https://github.com/MasterKN48/MERN-Stack-Login-Methods/pull/6
|https://bacmme.blogspot.com/2019/10/my-first-pull-request-hacktoberfest.html
|-

|https://github.com/jordanhui19 @jordanhui19] - Jordan Hui===

|#1: https://github.com/Half-Shot/matrix-appservice-discord/issues/558 <br> #2: https://github.com/hamzaolak/fast-read/issues/16 <br> #3: https://github.com/Zarel/Pokemon-Showdown-Client/issues/1384 <br> #4: https://github.com/beumerr/quaco/issues/4 / https://github.com/Zarel/Pokemon-Showdown-Client/issues/1384<br> 
|#1: https://github.com/Half-Shot/matrix-appservice-discord/pull/560 <br> #2: https://github.com/hamzaolak/fast-read/pull/18 <br> #3: https://github.com/Zarel/Pokemon-Showdown-Client/pull/1385 <br> #4: https://github.com/beumerr/quaco/pull/18 / https://github.com/Zarel/Pokemon-Showdown-Client/pull/1385<br>
|#1: https://jhuiosd600.blogspot.com/2019/10/first-contribution-of-hacktoberfest.html <br> #2: https://jhuiosd600.blogspot.com/2019/10/second-contribution-of-hacktoberfest.html <br> #3: https://jhuiosd600.blogspot.com/2019/10/week-3-of-hacktoberfest.html <br> #4: https://jhuiosd600.blogspot.com/2019/11/final-week-of-hacktoberfest.html <br>
|-
|https://github.com/nazneennahar @nazneennahar] - Nazneen Nahar===

|https://github.com/vinitshahdeo/Email-Signature-Template/issues/1#   <br> #2:https://github.com/sabamosleh/DataStructureExamples/issues/4 <br>#3https://github.com/ShivangiSingh17/Java-Jet/pull/168  <br> #4: https://github.com/vinitshahdeo/inspirational-quotes/issues/4
|https://github.com/vinitshahdeo/Email-Signature-Template/pull/16     <br> #2:https://github.com/sabamosleh/DataStructureExamples/pull/15  <br> #3 https://github.com/ShivangiSingh17/Java-Jet/pull/179 <br> #4: https://github.com/vinitshahdeo/inspirational-quotes/pull/536
|https://inspirationalnation.wordpress.com/2019/10/06/hacktoberfest-part1/  <br> #2:https://inspirationalnation.wordpress.com/2019/10/14/hacktoberfest-part2/ <br> #3 https://inspirationalnation.wordpress.com/2019/10/21/hacktober-part-3/ <br> #4: https://inspirationalnation.wordpress.com/2019/10/21/hacktoberfest-part-4/
|-
|[https://github.com/jatinAroraGit @JatinAroraGit] - Jatin Arora===

|1: https://github.com/edgi-govdata-archiving/web-monitoring-ui/issues/407 <br>
2: https://github.com/edgi-govdata-archiving/web-monitoring-ui/issues/411  <br>
3: https://github.com/codelab-fun/codelab/issues/1033 <br>
4: https://github.com/inuyasha82/chrome_parameters/issues/13
|1: https://github.com/edgi-govdata-archiving/web-monitoring-ui/pull/414 <br>
2: https://github.com/edgi-govdata-archiving/web-monitoring-ui/pull/421 <br>
3: https://github.com/codelab-fun/codelab/pull/1163 <br>
4: https://github.com/inuyasha82/chrome_parameters/pull/67
|1: https://jatinoopensource.wordpress.com/2019/10/01/lab-4-first-pull-request/  <br>
2: https://jatinoopensource.wordpress.com/2019/10/04/lab-5-the-second-pull-request/#more-149  <br>
3: https://jatinoopensource.wordpress.com/2019/10/18/lab-6-third-pr/  <br>
4: https://jatinoopensource.wordpress.com/2019/10/25/lab-7-final-pull-request/
|
|-
|-
|[https://github.com/kartik-budhiraja @kartik-budhiraja] - Kartik Budhiraja===

|#1: https://github.com/facebook/create-react-app/issues/7519 <br> #2: https://github.com/amaurymartiny/shoot-i-smoke/issues/280 <br> #3: https://github.com/amaurymartiny/shoot-i-smoke/issues/23 <br> #4: https://github.com/xlayers/xlayers/issues/327
|
* #1: https://github.com/facebook/create-react-app/pull/7816 <br>
* #2: https://github.com/amaurymartiny/shoot-i-smoke/pull/281 <br>
* #3: https://github.com/amaurymartiny/shoot-i-smoke/pull/292 <br>
* #4: https://github.com/xlayers/xlayers/pull/332 <br>
|* #1: https://kartikopensource.wordpress.com/2019/10/21/hacktoberfest-pr1/ <br>
* #2: https://kartikopensource.wordpress.com/2019/10/21/hacktoberfest-pr2/ <br>
* #3: https://kartikopensource.wordpress.com/2019/10/21/hacktoberfest-pr3/ <br>
* #4: https://kartikopensource.wordpress.com/2019/10/21/hacktoberfest-pr4/ <br>
|-


|https://github.com/jacob-shuman @jacob-shuman] - Jacob Shuman===

|#1 https://github.com/mearns/props-model/issues/1 <br> #2 https://github.com/sibnerian/electron-promise-ipc/issues/15
|#1 https://github.com/mearns/props-model/pull/2 <br> #2 https://github.com/sibnerian/electron-promise-ipc/pull/16
|#1 https://medium.com/@jacobshuman7/first-hacktoberfest-issue-8d79b4f1fa1b?sk=90914c5a5b78bc21cff8ec2334fb3e8e <br> #2 https://medium.com/@jacobshuman7/hacktoberfest-issue-2-8f5e4011bc95?sk=8ebef2f9ff2898284e5bcbf781b2119b
|-


|[https://github.com/MusaBajwa @MusaBajwa] - Musawar Bajwa===

|#1 https://github.com/Math-Computing-Society-MCS/Algorithms/issues/12 <br> #2 https://github.com/Swap76/Learn-JavaScript/issues/58 <br> #3 https://github.com/MadhavJivrajani/proJect-HaasiL/issues/2 <br> #4 https://github.com/Swap76/Learn-JavaScript/issues/270
|#1 https://github.com/Math-Computing-Society-MCS/Algorithms/pull/17 <br> #2 https://github.com/Swap76/Learn-JavaScript/pull/63 <br> #3  https://github.com/MadhavJivrajani/proJect-HaasiL/pull/4 <br> #4 https://github.com/Swap76/Learn-JavaScript/pull/274
|#1 https://musawarbajwa.wordpress.com/2019/10/07/lab-4/ <br> #2 https://musawarbajwa.wordpress.com/2019/10/15/0-2-release/ <br> #3 https://musawarbajwa.wordpress.com/2019/10/28/my-third-pr/ <br> #4 https://wordpress.com/block-editor/post/musawarbajwa.wordpress.com/72
|-


|[https://github.com/cyh0968 @cyh0968] - Yohan Choi===

|#1 https://github.com/nchand/BarCodeGenerator/issues/1 <br>#2 https://github.com/Swap76/Learn-JavaScript/issues/23 <br>#3 https://github.com/Swap76/Learn-JavaScript/issues/241 <br>#4 https://github.com/Swap76/Learn-JavaScript/issues/328
|#1 https://github.com/nchand/BarCodeGenerator/pull/2 <br>#2 https://github.com/Swap76/Learn-JavaScript/pull/322<br>#3 https://github.com/Swap76/Learn-JavaScript/pull/324 <br>#4 https://github.com/Swap76/Learn-JavaScript/pull/329
|#1 https://ychoi63.blogspot.com/2019/10/osd600-lab04-first-pull-request.html <br>#2 https://ychoi63.blogspot.com/2019/10/the-second-pull-request.html<br>#3 https://ychoi63.blogspot.com/2019/10/the-third-pull-request.html<br>#4 https://ychoi63.blogspot.com/2019/10/the-fourth-pull-request.html
|-


|[https://github.com/Manan311 @Manan311] - Manan Patel===

1: https://github.com/EduardoNunes5/TicTacToe/issues/3<br>
2: https://github.com/cherryWood55/Quiz-Game/issues/31<br>
3: https://github.com/Math-Computing-Society-MCS/Algorithms/issues/12<br>
4: https://github.com/Math-Computing-Society-MCS/Algorithms/issues/24
|
1: https://github.com/EduardoNunes5/TicTacToe/pull/4<br>
2: https://github.com/cherryWood55/Quiz-Game/pull/34<br>
3: https://github.com/Math-Computing-Society-MCS/Algorithms/pull/23<br>
4: https://github.com/Math-Computing-Society-MCS/Algorithms/pull/25
|
1: https://manan-patels-blog.blogspot.com/2019/09/hacktoberfest-2019.html
|-
