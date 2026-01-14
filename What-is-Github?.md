Github is an software application of Git, a version control technology.

Version control is a critical part of every project with multiple collaborators. Github serves 2 purposes: to store and to manage.

What is version control?

Imagine 5 people trying to draw on the same canvas simultaneously. It doesn't work very well right? Every version of code depends on a complete code form to run. If your code works perfectly fine but some other guy's untested vibe coded jank is also present, complications and troubleshooting difficulties arise. Github splits and isolates each work section into branches.

Start by imagining(lots of this, I know) the base project. This is the _main_ branch. This branch supposedly ONLY contains tested and approved code. Only the main branch should ever run in a finished project. For this reason, main is protected, meaning you can't directly commit to it(send your changes towards it).

Therefore, to safely send changes, we create localized copies of the code called a branch. Branches are what we do ALL our development on. These are experimental enviroments where you can make all your changes safely without crashing the code, damaging existing code, and making permanent changes.