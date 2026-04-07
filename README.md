# Hello World Plugin 👋

A simple plugin that adds a `/hello` command to Claude Code. Perfect for beginners learning to create Claude Code plugins!

## ✨ Features

- 🎨 Creative and friendly greetings
- 📅 Current date and time display
- 😄 Random programming jokes
- 💡 Helpful Claude Code tips
- 🚀 Simple example for plugin development learning

## 📦 Installation

### From Marketplace (Recommended)

```bash
claude plugin add ~/.claude/plugins/plugins-plus/hello-world-plugin
```

Or use the full path to this directory.

### Manual Installation

```bash
git clone https://github.com/yourname/hello-world-plugin
claude plugin add ./hello-world-plugin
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
hello-world-plugin/
├── .claude-plugin/
│   ├── marketplace.json    # Marketplace configuration
│   └── plugin.json         # Plugin manifest
├── commands/
│   └── hello.md           # Command definition and instructions
└── README.md              # This file
```

## 🛠️ Development

### File Descriptions

- **marketplace.json** - Configuration for the Claude Code plugin marketplace
- **plugin.json** - Plugin metadata and command definitions
- **commands/hello.md** - Instructions for how Claude should handle the `/hello` command

### Customizing

1. Edit `commands/hello.md` to change how the `/hello` command behaves
2. Update `plugin.json` to modify plugin metadata
3. Update `marketplace.json` to change marketplace listing information

## 📤 Publishing

To publish this plugin to the marketplace:

1. Update the following in both `.claude-plugin/marketplace.json` and `.claude-plugin/plugin.json`:
   - `author` - Your name
   - `homepage` - Your GitHub repo URL
   - `repository.url` - Your git repository URL

2. Push to a public GitHub repository

3. Submit via Claude Code marketplace

## 📝 License

MIT License - feel free to use this as a template for your own plugins!

## 🤝 Contributing

This is a learning plugin. Feel free to fork and modify it to create your own awesome Claude Code plugins!

## 📚 Learn More

- [Claude Code Plugin Documentation](https://docs.anthropic.com/en/docs/claude-code/plugins)
- [Creating Your First Plugin](https://docs.anthropic.com/en/docs/claude-code/plugins/creating)
