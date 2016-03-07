Welcome to my .emacs.d wiki!

* What is so special about this =.emacs.d=?

I was missing robust (loading very fast) =.emacs.d= which would solve following problems: 

- open and allow closing files easily (so I can easily close them)
- support goto-definition command (so I can easily browse through the files)
- provide command-palette (so if I want to find a command which connects via ssh, I can search through =docstring= s)
- use permanent session storage rather than =M-x recover-session=
- provide some kind of an overview
- the whole setup could be transferred via one =init.el=
- trying new plugins without persisting them on my computer
- automatic watching of the plugins so they get reloaded
- clipboard integration with OS, both graphics-mode and =-nw= (term) mode
- allow longer than 2-keystrokes =key-chord= s
- provide command mode, vim-like mode, where selecting text, together with ace-jump-mode is simple
- listing enabled plugins and disabling them made easier
- provide easy access to snippets and browsing them in additional sub-buffer if needed
- ability to access GTK's buffers in two-manner-binding

* Inspired by (research)

awesome-emacs https://github.com/emacs-tw/awesome-emacs#starter-kit

|starter-kit|url|comment?|
|emacs24-starter-kit|[[https://github.com/eschulte/emacs24-starter-kit/]]||
|spacemacs|[[https://github.com/syl20bnr/spacemacs]]|awesome powerline mode, bidings... C-c SPC C-c etc...|
|prelude|[[https://github.com/bbatsov/prelude]]||
|aaron|[[https://github.com/aaronbieber/dotfiles/tree/master/configs/emacs.d]]|nice evil mode, https://www.youtube.com/watch?v=JWD1Fpdd4Pc|

** Running starter kits

|starter kit|command|
|

* Try it (on Ubuntu, without)

all you need is =emacs24=

#+BEGIN_EXAMPLE
   apt-get install emacs24 || sudo apt-get install emacs24
   DIR=/tmp/azed
   git clone git@github.com:arjamizo/.emacs.d.git $DIR || (cd $DIR; git fetch --all); EMACS_USER_DIRECTORY=$DIR /usr/bin/emacs -nw
#+END_EXAMPLE