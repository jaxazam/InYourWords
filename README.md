# InYourWords

Teach an AI model to write the way you do, using your own writing.

> InYourWords is in early development and has no release to install.
> [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) holds the design and the plan.

## What it is

InYourWords is a command-line tool. You give it writing you have already
done, such as your sent email. It prepares that writing as training examples
and uses them to fine-tune a language model, so the model drafts text that
sounds like you.

You need to be able to copy a command into a terminal. You do not need to
read or change code.

## Why

A general assistant writes in a general voice, and describing your style in a
prompt only goes so far. Training a model on things you wrote goes further.
Most of that work is preparing the writing safely, and this tool does it.

## How it works

1. **Collect.** Point the tool at an export of your writing. It reads the
   file and never changes it.
2. **Clean.** It sets aside what would teach the wrong thing, such as
   duplicates and automated messages, and it replaces private details such as
   names, addresses and phone numbers.
3. **Build.** It turns what is left into training examples.
4. **Train.** It fine-tunes a model on Thinking Machines' Tinker.
5. **Use and improve.** Optionally, it hosts the model and learns from your
   corrections.

## Your writing stays yours

- Your writing, your settings and your trained model are never stored in
  this project. Your writing and settings stay on your machine.
- Nothing is sent to an outside service unless you turn that on and name the
  service.
- The tool can show you what it sent and where.
- You can ask why any piece of writing was kept or left out.
- The project collects no usage data.

## Contributing

One maintainer builds the project in the open and is learning along the way.
Questions and ideas are welcome as issues.

Before changing anything, read:

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the goals, the limits and
  the shape of the code
- [docs/QUALITY.md](docs/QUALITY.md) for the checks every change must pass
- [AGENTS.md](AGENTS.md) for the instructions coding agents follow

AI coding agents help write this project. A person reviews every change.

## License

[Apache License 2.0](LICENSE)
