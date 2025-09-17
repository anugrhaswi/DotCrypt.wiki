# 🔮 DotCrypt - Advanced Text Encryption System

Welcome to the DotCrypt documentation! Transform your text into mysterious dot patterns using advanced Python encryption with Base62 compression.

---

## 📋 **Table of Contents**
- [What is DotCrypt?](#what-is-dotcrypt)
- [Features](#features)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [How It Works](#how-it-works)
- [Advanced Usage](#advanced-usage)
- [Technical Details](#technical-details)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)

---

## 🎯 **What is DotCrypt?**

DotCrypt is a Python-based text encryption tool that converts your messages into unique dot patterns using randomized substitution mapping. Unlike traditional encryption that outputs random characters, DotCrypt creates visually appealing dot sequences that can be easily shared and recognized.

### **Key Concepts:**
- **Input:** Any text (letters, numbers, emojis, special characters)
- **Output:** Sequences of dots and spaces (`. .. ... .... .....`)
- **Encryption:** Randomized mapping ensures different outputs each time
- **Compression:** Base62 encoding reduces key file size by ~60%

---

## ✨ **Features**

### **🔐 Core Encryption**
- **100+ Character Support** - Letters, numbers, punctuation, international characters, and emojis
- **Randomized Substitution** - Each character maps to unique dot patterns
- **Variable Output** - Same input creates different encrypted patterns each run
- **Bidirectional** - Full encryption and decryption capabilities

### **💾 Advanced Technology**
- **Base62 Compression** - Compact key storage with significant size reduction
- **Binary File Format** - Efficient `.ab` key files with UTF-8 encoding
- **Cross-Platform** - Works on Windows, macOS, and Linux

### **🖥️ User Experience**
- **Interactive CLI** - Menu-driven interface for easy navigation
- **Clipboard Integration** - Automatic copying with `pyperclip`
- **Error Handling** - Graceful handling of missing files and invalid inputs
- **Educational Focus** - Perfect for learning encryption concepts

---

## 📦 **Installation**

### **Requirements**
- Python 3.6 or higher
- `pyperclip` library for clipboard functionality

### **Step-by-Step Setup**

1. **Clone the Repository**
git clone https://github.com/AnugrahaBhujel/dotcrypt.git
cd dotcrypt

text

2. **Install Dependencies**
pip install pyperclip

text

3. **Run DotCrypt**
python dotcrypt.py

text

### **Linux Additional Setup**
For clipboard functionality on Linux, install one of these:
Ubuntu/Debian
sudo apt-get install xclip

Or alternatively
sudo apt-get install xsel

text

---

## 🚀 **Quick Start**

### **Basic Encryption**
1. Run `python dotcrypt.py`
2. Choose option `1` (Encrypt)
3. Enter your message: `Hello World! 🌍`
4. DotCrypt generates encrypted output: `.. ... .... ..... .. ... ....`
5. Key file `bokachokabeho.ab` is automatically created

### **Basic Decryption**
1. Run `python dotcrypt.py`
2. Choose option `2` (Decrypt)
3. Paste your encrypted dots: `.. ... .... ..... .. ... ....`
4. Enter key filename: `bokachokabeho.ab`
5. Original message is recovered and displayed

### **Example Session**
🔮 DotCrypt - Advanced Text Encryption System 🔮

Encrypt

Decrypt

Exit

Choice: 1

Enter the text to encrypt: Hello World!

Encrypted: .. .. ....... .... ...... .. .. .... ... ...... ..

Key saved to: bokachokabeho.ab
Result copied to clipboard!

text

---

## 🔧 **How It Works**

### **Encryption Process**
1. **Character Analysis** - DotCrypt identifies all unique characters in your input
2. **Random Mapping** - Each character gets mapped to a random dot pattern (1-10 dots)
3. **Pattern Generation** - Text converts to dot sequences with spaces as separators
4. **Key Creation** - Character mappings stored in compressed binary format
5. **Output** - Encrypted dots displayed and copied to clipboard

### **Key File Structure**
- **Format:** Binary `.ab` files with UTF-8 encoding
- **Compression:** Base62 encoding for ~60% size reduction
- **Content:** Character-to-dot-pattern mapping dictionary
- **Security:** Each encryption creates a unique key file

### **Decryption Process**
1. **Key Loading** - DotCrypt reads the specified `.ab` key file
2. **Pattern Parsing** - Encrypted dots split into individual patterns
3. **Reverse Mapping** - Each dot pattern matched to original character
4. **Text Reconstruction** - Characters combined to restore original message

---

## 🎓 **Advanced Usage**

### **Custom Key Filenames**
While DotCrypt defaults to `bokachokabeho.ab`, you can rename key files:
After encryption, rename the key file
mv bokachokabeho.ab my_secret_key.ab

Use custom name during decryption
When prompted, enter: my_secret_key.ab
text

### **Batch Processing**
For multiple messages, create separate key files:
Message 1: Creates bokachokabeho.ab
python dotcrypt.py

Rename key for message 1
mv bokachokabeho.ab message1_key.ab

Message 2: Creates new bokachokabeho.ab
python dotcrypt.py

Rename key for message 2
mv bokachokabeho.ab message2_key.ab

text

### **Security Best Practices**
- **Keep key files secure** - Without the `.ab` file, decryption is impossible
- **Use unique keys** - Don't reuse key files for multiple messages
- **Backup important keys** - Store copies of critical key files safely
- **Verify decryption** - Always test decryption before deleting originals

---

## 🛠️ **Technical Details**

### **Algorithm Overview**
- **Type:** Substitution cipher with randomized mapping
- **Character Set:** Unicode support for international characters and emojis
- **Pattern Length:** 1-10 dots per character (randomized)
- **Separator:** Single space between character patterns
- **Compression:** Base62 encoding (0-9, A-Z, a-z)

### **File Specifications**
Key File Format (.ab):
├── Binary encoding with UTF-8 support
├── Base62 compressed character mappings
├── Dictionary structure: {character: dot_pattern}
└── Average size: 40-60% smaller than uncompressed

text

### **Performance Characteristics**
- **Speed:** Near-instantaneous for typical message lengths
- **Memory:** Minimal RAM usage, processes character-by-character
- **Storage:** Compressed key files typically under 1KB for most messages
- **Scalability:** Handles messages from single words to full documents

---

## ❓ **Troubleshooting**

### **Common Issues**

**"No module named 'pyperclip'"**
pip install pyperclip

text

**"Key file not found"**
- Ensure the `.ab` file exists in the DotCrypt directory
- Check filename spelling (case-sensitive)
- Verify file wasn't moved or deleted

**"Clipboard functionality not working"**
- **Linux:** Install `xclip` or `xsel`
- **Windows/Mac:** Usually works automatically
- **Fallback:** Manually copy output from terminal

**"Invalid encrypted text format"**
- Ensure encrypted text contains only dots and spaces
- Verify no characters were lost during copy/paste
- Check that correct key file is being used

### **Linux Clipboard Setup**
Test clipboard functionality
echo "test" | xclip -selection clipboard

If error occurs, install missing package:
sudo apt-get install xclip

OR
sudo apt-get install xsel

text

---

## 🤝 **Contributing**

We welcome contributions to make DotCrypt even better!

### **Ways to Contribute**
- 🐛 **Report bugs** - Use GitHub Issues
- 💡 **Suggest features** - Share creative ideas
- 📝 **Improve documentation** - Help make instructions clearer
- 🔧 **Submit code** - Create pull requests with improvements

### **Development Setup**
1. Fork the repository
2. Create a feature branch: `git checkout -b feature-name`
3. Make your changes and test thoroughly
4. Submit a pull request with description of changes

### **Code Style Guidelines**
- Follow PEP 8 Python style guidelines
- Add comments for complex logic
- Include docstrings for new functions
- Test all changes before submitting

---

## 📚 **Additional Resources**

- **[GitHub Repository](https://github.com/AnugrahaBhujel/dotcrypt)** - Latest code and releases
- **[Issues](https://github.com/AnugrahaBhujel/dotcrypt/issues)** - Bug reports and feature requests
- **[Discussions](https://github.com/AnugrahaBhujel/dotcrypt/discussions)** - Community conversations
- **[Creative Ideas](Creative-Ideas-&-Use-Cases)** - Explore unique applications

---

## 📞 **Support**

Need help? Here's how to get support:

1. **Check this wiki** - Most questions are answered here
2. **Search existing issues** - Your question might already be answered
3. **Create new issue** - For bugs or feature requests
4. **Start discussion** - For general questions or ideas

---

*Created with ❤️ by Anugraha Bhujel as a Python learning project exploring encryption concepts, file I/O, and data compression techniques.*

**Ready to transform your messages into mysterious dot patterns? Let's encrypt!