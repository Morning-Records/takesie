# How it works

## What's ours

All of the language: its syntax, the reader, the checker, the machine that runs it, the memory of the past, the parts, the looks and the way it draws a screen. It has no packages inside, no parser generator, no React or other UI library, and it never hands a program to JavaScript's `eval`.

Like every language, it stands on something. Takesie is written in JavaScript, and browsers show its apps as HTML and CSS.

The typefaces used to draw the logo are other people's. They're listed in [THIRD-PARTY.md](../THIRD-PARTY.md).

## From text to app

1. **Reading.** The program is split into words, numbers and symbols, then turned into a tree of what's inside what.
2. **Checking.** Every name is looked up before anything runs. Unknown names, wrong inputs and changes to things that can't change are caught here.
3. **Running.** The program runs in short slices with a rest in between, so a loop that never ends can't freeze the page.
4. **Showing.** Only the parts of the screen that are different get changed.

## How it remembers

Lists and groups are never changed in place. A change makes a new one and shares what it can with the old one, so keeping the past is cheap.

Each change is written down with the tap it belongs to. That's how `undo` can take back a whole tap at once.

## The first line

`takesie 1` says what a program is written in, and which version of the language it needs. Nothing runs without it.

## Finished files

An app turns into one web page file, with everything it needs inside. Finished files carry a Takesie signature that shows they were made with it. It holds no personal information, and it contacts nobody.

## Safety

Words from a program or its data always go on the page as text, never as HTML. Links only follow web, mail and phone addresses. Pictures, sound and video only load over `https`. A program can't reach the page around it, the network or other files.
