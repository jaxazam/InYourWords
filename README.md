# InYourWords

Teach an AI model to write the way you do, using your own writing.

> **Status: early design.** There is nothing to install yet. The plan is in
> [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## What it is

InYourWords is a command-line tool. You give it writing you have already
done, starting with your sent email. It prepares that writing as training
examples and uses them to fine-tune a language model, so the model drafts
text that sounds like you.

It is built for people who can copy a command into a terminal. You should not
need to read or change code to use it.

## Why

A general assistant writes in a general voice. Describing your style in a
prompt only goes so far. Training a model on things you really wrote goes
further, and preparing that writing safely is most of the work. This tool
does that work.

## How it will work

1. **Collect.** Point the tool at an export of your writing. It reads the
   file and never changes it.
2. **Clean.** It sets aside what would teach the wrong thing, such as
   duplicates and automated messages, and it replaces private details such as
   names, addresses and phone numbers.
3. **Build.** It turns what is left into training examples.
4. **Train.** It fine-tunes a model on Thinking Machines' Tinker.
5. **Use and improve.** Optionally, it hosts the model and learns from your
   corrections.

Work starts with steps 1 to 3 for email.

## Your writing stays yours

These are design commitments. The code that keeps them is not written yet.

- Your writing, your settings and your trained model are never stored in
  this project. Your writing and settings stay on your machine.
- Nothing is sent to an outside service unless you turn that on and name the
  service.
- The tool can show you what it sent and where.
- You can ask why any piece of writing was kept or left out.
- The project collects no usage data.

## Getting started

Not yet. Install and first-run instructions arrive with the first release.

## Contributing

The project is built in the open by one maintainer who is learning as it
goes. Questions and ideas are welcome as issues.

Before changing anything, read:

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the goals, the limits and
  the shape of the code
- [docs/QUALITY.md](docs/QUALITY.md) for the checks every change must pass
- [AGENTS.md](AGENTS.md) for the working rules, written for coding agents and
  useful for people

AI coding agents help write this project. A person reviews every change.

## License

[Apache License 2.0](LICENSE)
