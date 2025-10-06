# 🔐 Caesar Cipher Encryption/Decryption Tool

![Caesar Cipher Tool](https://github.com/aniketsable/Project_Caeser_Cipher_Tool/blob/main/Presentation/Caeser%20Cipher%20Presentation%20Photo.png)

A modern, interactive web-based tool for encrypting and decrypting text using the classic Caesar Cipher algorithm. Built with pure HTML, CSS, and JavaScript as part of Week 3 Project assignment.

## 📋 Table of Contents

- [About](#about)
- [Features](#features)
- [Demo](#demo)
- [Installation](#installation)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Examples](#examples)
- [Technologies Used](#technologies-used)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

## 🎯 About

The Caesar Cipher is one of the earliest and simplest encryption techniques. Named after Julius Caesar, who used it to protect military messages, this cipher works by shifting each letter in the plaintext by a fixed number of positions down the alphabet.

This project provides an easy-to-use interface for both encrypting and decrypting messages using the Caesar Cipher technique, with additional features for handling case sensitivity and special characters.

## ✨ Features

- **Dual Functionality**: Both encryption and decryption in one tool
- **Customizable Shift Value**: Choose any shift value for your cipher
- **Adjustable Modulo**: Customize alphabet length (default: 26)
- **Case Handling Options**:
  - Maintain original case
  - Convert to lowercase
  - Convert to uppercase
- **Foreign Character Handling**:
  - Ignore symbols (keep them unchanged)
  - Remove symbols completely
- **User-Friendly Interface**: Clean, modern, and responsive design
- **Real-Time Results**: Instant encryption/decryption output
- **No Backend Required**: Works entirely in the browser

## 🚀 Demo

[Live Demo](#) *(Add your deployed link here)*

## 📥 Installation

### Method 1: Clone the Repository

```bash
# Clone the repository
git clone https://github.com/aniketsable/Project_Caeser_Cipher_Tool.git

# Navigate to the project directory
cd Project_Caeser_Cipher_Tool

# Open index.html in your preferred web browser
```

### Method 2: Download ZIP

1. Click on the green "Code" button on GitHub
2. Select "Download ZIP"
3. Extract the ZIP file
4. Open `index.html` in your web browser

### Method 3: Using Local Server (Optional)

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (http-server)
npx http-server

# Then open http://localhost:8000 in your browser
```

## 📖 Usage

### Step-by-Step Guide

1. **Open the Tool**
   - Open `index.html` in any modern web browser (Chrome, Firefox, Safari, Edge)

2. **Select Operation**
   - Choose either **Encrypt** or **Decrypt** using the radio buttons

3. **Enter Shift Value**
   - Input a number representing how many positions to shift each letter
   - Example: Shift value of 3 means A → D, B → E, etc.
   - Valid range: Any integer (negative values shift backward)

4. **Set Modulo Value**
   - Enter the alphabet length (default: 26 for English alphabet)
   - This determines how the cipher wraps around

5. **Choose Letter Case**
   - **Maintain Case**: Keeps original uppercase/lowercase formatting
   - **Lowercase**: Converts entire output to lowercase
   - **Uppercase**: Converts entire output to uppercase

6. **Handle Foreign Characters**
   - **Ignore**: Keeps symbols, numbers, and special characters unchanged in their positions
   - **Remove**: Strips all non-alphabetic characters from output

7. **Enter Your Text**
   - Type or paste the text you want to encrypt/decrypt in the input field
   - The tool handles both uppercase and lowercase letters

8. **Submit**
   - Click the **Submit** button to process your text
   - View the result in the output section below

### Quick Start Example

```
Operation: Encrypt
Shift Value: 3
Modulo Value: 26
Letter Case: Maintain Case
Foreign Key: Ignore
Input Text: HELLO

Click Submit → Output: KHOOR
```

## 🔧 How It Works

### Caesar Cipher Algorithm

The Caesar Cipher shifts each letter by a fixed number of positions in the alphabet:

**Encryption Formula:**
```
E(x) = (x + shift) mod 26
```

**Decryption Formula:**
```
D(x) = (x - shift) mod 26
```

Where:
- `x` = position of letter in alphabet (A=0, B=1, ..., Z=25)
- `shift` = number of positions to shift
- `mod 26` = wraps around the alphabet (or custom modulo value)

### Implementation Details

The JavaScript implementation:
1. Takes user input from the form
2. Processes each character individually
3. Checks if the character is alphabetic
4. Applies the shift formula while preserving case (if selected)
5. Handles non-alphabetic characters based on user preference
6. Displays the final result

### Example Walkthrough

**Encrypting "HELLO" with shift 3:**
- H (position 7) + 3 = K (position 10)
- E (position 4) + 3 = H (position 7)
- L (position 11) + 3 = O (position 14)
- L (position 11) + 3 = O (position 14)
- O (position 14) + 3 = R (position 17)
- **Result: "KHOOR"**

**Decrypting "KHOOR" with shift 3:**
- K (position 10) - 3 = H (position 7)
- H (position 7) - 3 = E (position 4)
- O (position 14) - 3 = L (position 11)
- O (position 14) - 3 = L (position 11)
- R (position 17) - 3 = O (position 14)
- **Result: "HELLO"**

## 📁 Project Structure

```
Project_Caeser_Cipher_Tool/
│
├── index.html          # Main HTML file with UI structure and integration
├── style.css           # Styling, layout, and responsive design
├── script.js           # Caesar Cipher implementation and DOM manipulation
├── README.md           # Project documentation (this file)
│
└── Presentation/
    └── Caeser Cipher Presentation Photo.png  # Project screenshot
```

### File Descriptions

- **index.html**: Contains the structure of the user interface, input fields, buttons, and output section. Integrates both CSS and JavaScript files.

- **style.css**: Handles all styling including layout, colors, fonts, button styles, hover effects, and responsive design for mobile and desktop.

- **script.js**: Contains the complete Caesar Cipher algorithm logic, event handlers, DOM manipulation, and all functional requirements.

- **README.md**: Comprehensive documentation including project details, usage instructions, examples, and technical information.

## 💡 Examples

### Example 1: Basic Encryption
```
Input Text: "HELLO"
Operation: Encrypt
Shift: 3
Modulo: 26
Case: Maintain Case
Foreign Keys: Ignore

Output: "KHOOR"
```

### Example 2: Basic Decryption
```
Input Text: "KHOOR"
Operation: Decrypt
Shift: 3
Modulo: 26
Case: Maintain Case
Foreign Keys: Ignore

Output: "HELLO"
```

### Example 3: Encryption with Spaces
```
Input Text: "HELLO WORLD"
Operation: Encrypt
Shift: 3
Modulo: 26
Case: Maintain Case
Foreign Keys: Ignore

Output: "KHOOR ZRUOG"
```

### Example 4: Lowercase Conversion
```
Input Text: "KHOOR"
Operation: Decrypt
Shift: 3
Modulo: 26
Case: Lowercase
Foreign Keys: Ignore

Output: "hello"
```

### Example 5: Uppercase Conversion
```
Input Text: "hello"
Operation: Encrypt
Shift: 5
Modulo: 26
Case: Uppercase
Foreign Keys: Ignore

Output: "MJQQT"
```

### Example 6: Symbol Removal
```
Input Text: "Hello, World! 123"
Operation: Encrypt
Shift: 5
Modulo: 26
Case: Uppercase
Foreign Keys: Remove

Output: "MJQQTBTWQI"
```

### Example 7: Symbol Preservation
```
Input Text: "Hello, World!"
Operation: Encrypt
Shift: 5
Modulo: 26
Case: Maintain Case
Foreign Keys: Ignore

Output: "Mjqqt, Btwqi!"
```

### Example 8: ROT13 (Popular Variant)
```
Input Text: "HELLO"
Operation: Encrypt
Shift: 13
Modulo: 26
Case: Maintain Case
Foreign Keys: Ignore

Output: "URYYB"
```

### Example 9: Mixed Case Input
```
Input Text: "HeLLo WoRLd"
Operation: Encrypt
Shift: 7
Modulo: 26
Case: Maintain Case
Foreign Keys: Ignore

Output: "OlSSv DvYSk"
```

### Example 10: Negative Shift (Backward)
```
Input Text: "HELLO"
Operation: Encrypt
Shift: -3
Modulo: 26
Case: Maintain Case
Foreign Keys: Ignore

Output: "EBIIL"
```

## 🛠️ Technologies Used

- **HTML5** - Structure and semantic markup
- **CSS3** - Styling, layout, flexbox, and responsive design
- **JavaScript (ES6+)** - Caesar Cipher algorithm, DOM manipulation, and event handling
- **Git** - Version control
- **GitHub** - Repository hosting and collaboration

## 📋 Project Requirements Met

This project fulfills all Week 3 assignment requirements:

### 1. User Interface ✅
- Interactive UI using HTML and CSS
- Input fields for plaintext/ciphertext
- Shift value input
- Modulo value input
- Letter case handling options
- Foreign key handling options

### 2. Functionality in JavaScript ✅
- Caesar Cipher logic for encryption
- Caesar Cipher logic for decryption
- User-defined shift value
- Case options: maintain, lowercase, uppercase
- Foreign key handling: ignore or remove symbols
- Result display on submit button click

### 3. Files Included ✅
- `index.html` - UI and JS integration
- `style.css` - Complete styling
- `script.js` - Cipher implementation
- `README.md` - Project documentation

## 🤝 Contributing

Contributions are welcome! Here's how you can help improve this project:

### Steps to Contribute

1. **Fork the repository**
   ```bash
   Click the "Fork" button on GitHub
   ```

2. **Clone your fork**
   ```bash
   git clone https://github.com/your-username/Project_Caeser_Cipher_Tool.git
   ```

3. **Create a new branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **Make your changes**
   - Add new features
   - Fix bugs
   - Improve documentation
   - Enhance UI/UX

5. **Commit your changes**
   ```bash
   git commit -am 'Add: description of your changes'
   ```

6. **Push to your branch**
   ```bash
   git push origin feature/your-feature-name
   ```

7. **Create a Pull Request**
   - Go to the original repository
   - Click "New Pull Request"
   - Describe your changes

### Contribution Ideas

- Add support for other cipher types (Vigenère, Atbash, etc.)
- Implement file upload/download functionality
- Add cipher strength analysis
- Create multiple language support
- Add dark mode toggle
- Improve mobile responsiveness
- Add unit tests

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

### MIT License Summary

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software.
```

## 👨‍💻 Author

**Aniket Sabale**

- GitHub: [@aniketsable](https://github.com/aniketsable)
- Project Repository: [Caesar Cipher Tool](https://github.com/aniketsable/Project_Caeser_Cipher_Tool)

## 🙏 Acknowledgments

- Inspired by the historical Caesar Cipher encryption technique used by Julius Caesar around 58 BC
- Built as part of Week 3 Project assignment
- Thanks to the open-source community for inspiration and best practices
- Special thanks to instructors and peers for guidance and feedback

## 🐛 Known Issues

Currently, there are no known issues. If you find a bug, please [open an issue](https://github.com/aniketsable/Project_Caeser_Cipher_Tool/issues).

## 🔮 Future Enhancements

Planned features for future versions:

- [ ] Multiple cipher algorithm support
- [ ] Frequency analysis tool
- [ ] Brute force decryption option
- [ ] Save/load encrypted messages
- [ ] Copy to clipboard functionality
- [ ] Keyboard shortcuts
- [ ] Animation effects
- [ ] Multi-language support
- [ ] Dark mode theme
- [ ] Mobile app version

## 📞 Support

If you encounter any issues, have questions, or need help:

- **Issues**: [Open an issue](https://github.com/aniketsable/Project_Caeser_Cipher_Tool/issues) on GitHub
- **Discussions**: Use GitHub Discussions for general questions
- **Email**: Contact the author directly for urgent matters

## 📚 Additional Resources

Learn more about Caesar Cipher and cryptography:

- [Caesar Cipher - Wikipedia](https://en.wikipedia.org/wiki/Caesar_cipher)
- [Classical Cipher - Cryptography](https://en.wikipedia.org/wiki/Classical_cipher)
- [Introduction to Cryptography](https://www.khanacademy.org/computing/computer-science/cryptography)
- [History of Cryptography](https://www.cryptomuseum.com/crypto/caesar.htm)

## ⭐ Show Your Support

If you find this project useful or interesting:

- Give it a ⭐ on GitHub
- Share it with others
- Fork it and build your own version
- Contribute to make it better

---

**Made with ❤️ by Aniket Sabale**

---

*Last Updated: October 2025*