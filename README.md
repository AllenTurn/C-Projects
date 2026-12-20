# Learning C

[![C](https://img.shields.io/badge/C-C11-blue?logo=c&logoColor=white)](https://en.cppreference.com/w/c)
[![Status](https://img.shields.io/badge/status-in%20progress-success)](#goal)
[![Notes](https://img.shields.io/badge/notes-learning%20in%20public-blue)](#about)

A pile of C exercises, experiments, and small programs from learning the language. The messy ones stay. A crash, a warning, or a pointer that did not point where I thought is usually the useful part.

## Contents

- [About](#about)
- [What you'll find here](#what-youll-find-here)
- [Layout](#layout)
- [Running something](#running-something)
- [Goal](#goal)

## About

This repo is the record of learning C, not a set of finished answers. I keep the code, the mistakes, and whatever I figured out after something printed garbage or segfaulted. If a file only exists because I was trying to see what a pointer actually did, it still belongs here.

## What you'll find here

- Short exercises on the basics: variables, types, and operators
- `if`, loops, and the habit of checking the case I forgot
- Functions, arrays, and strings
- Pointers, stack and heap, and the `malloc` / `free` pairs I have to account for
- Structs, headers, and how a program is split across files
- Experiments that exist to poke at one thing until it makes sense
- Small projects once that thing sticks

## Layout

```text
.
├── exercises/      # one folder per topic, small programs
├── experiments/    # throwaway code, including the versions that crash
├── projects/       # slightly bigger programs, still mine
└── notes/          # what broke, and what I had wrong
