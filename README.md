# Hello World Plugin 👋

A simple plugin that adds a `/hello` command to Claude Code. Perfect for beginners learning to create Claude Code plugins!

## ✨ Features

- 🎨 Creative and friendly greetings
- 📅 Current date and time display
- 😄 Random programming jokes
- 💡 Helpful Claude Code tips
- 🚀 Simple example for plugin development learning

## 📦 Installation

### Method 1: Install from GitHub (Recommended)

```bash
claude plugin add git@github.com:qinmaopanpan/myFirstClaudePlugin.git
```

Or using HTTPS:

```bash
claude plugin add https://github.com/qinmaopanpan/myFirstClaudePlugin.git
```

### Method 2: Install from Local Directory

```bash
git clone https://github.com/qinmaopanpan/myFirstClaudePlugin.git
claude plugin add ./myFirstClaudePlugin
```

## 🎯 Usage

Simply type:

```
/hello
```

Claude will respond with:
- A creative greeting
- Current date and time
- A random programming joke
- A helpful Claude Code tip

## 📁 Plugin Structure

```
myFirstClaudePlugin/
├── .claude-plugin/
│   └── plugin.json         # Plugin manifest
├── commands/
│   └── hello.md           # Command definition and instructions
└── README.md              # This file
```

## 🛠️ Development

### File Descriptions

- **plugin.json** - Plugin metadata and command definitions
- **commands/hello.md** - Instructions for how Claude should handle the `/hello` command

### Customizing

1. Edit `commands/hello.md` to change how the `/hello` command behaves
2. Update `plugin.json` to modify plugin metadata (name, author, etc.)

## 📝 License

MIT License - feel free to use this as a template for your own plugins!

## 🤝 Contributing

This is a learning plugin. Feel free to fork and modify it to create your own awesome Claude Code plugins!

## 📚 Learn More

- [Claude Code Plugin Documentation](https://docs.anthropic.com/en/docs/claude-code/plugins)
- [Creating Your First Plugin](https://docs.anthropic.com/en/docs/claude-code/plugins/creating)
