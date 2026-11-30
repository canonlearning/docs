# Change a course

You don't have to write a course from scratch to have your own. Every Canon
Learning course can be copied and changed, so if you want a different
example in a lesson, a shorter reading, or your own practice problems, you
take a copy and edit it. You can do all of it on github.com without
installing anything.

Say you want to change a sentence in
[Probability 1](https://canonlearning.io/probability-1/). Go to
[its repository](https://github.com/canonlearning/probability-1) and press
Fork. That gives you a full copy under your own account, and nothing you do
to it touches the original.

A fresh fork isn't published yet, because GitHub leaves that switched off
until you ask. In your fork, open Settings, go to Pages, and set the source
to "GitHub Actions". Then open the Actions tab and turn workflows on. You
only do this once.

Now make the change. Each lesson is one Markdown file in the `lessons`
folder, so open `lessons/conditional-probability.md`, press the pencil,
edit the sentence, and commit. The commit kicks off a build, and a minute or
two later your version of the course is live at
`https://<your-name>.github.io/probability-1/`.

Problems and slides work the same way. Problems are in `problems`, slide
decks are in `lectures`, and [Make a course](make-a-course.md) walks through
what goes in each kind of file.

As for what you're allowed to do with it: the content is licensed CC BY 4.0,
which means you can change it and publish it, including for a class that
charges tuition, as long as you say where it came from. The exact terms are
in the course's `LICENSE.md`.
