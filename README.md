# Nutri Delight Launch Page

A modern, interactive landing page for Nutri Delight - a health and nutrition brand offering organic, high-protein, gluten-free products.

## Features

### 🌱 Product Landing Page
- Clean, modern design with responsive layout
- Highlight of key product features (High Protein, Organic Ingredients, Gluten-Free)
- Pre-order call-to-action with promotional offer

### 🐍 Python Code IDE
An integrated in-browser Python code editor and execution environment, perfect for:
- Nutritional calculations
- Recipe scripting
- Educational demonstrations
- Custom meal planning algorithms

#### IDE Features:
- **Syntax-highlighted code editor** with dark theme
- **Tab key support** for proper Python indentation (4 spaces)
- **In-browser Python execution** using Pyodide (WebAssembly-based Python)
- **Demo mode fallback** - validates syntax and shows sample output when Python environment is loading
- **Clear output functionality** for a clean workspace
- **Responsive design** that works on desktop and mobile devices

#### How to Use the Python IDE:
1. Write or modify Python code in the editor
2. Click the "▶ Run Code" button to execute your code
3. View output in the console area below the editor
4. Click "🗑️ Clear Output" to clear the console

#### Example Use Cases:
```python
# Calculate daily protein intake
def calculate_protein(weight_kg, activity_level):
    protein_multipliers = {
        'sedentary': 0.8,
        'moderate': 1.2,
        'active': 1.6
    }
    multiplier = protein_multipliers.get(activity_level, 1.0)
    return weight_kg * multiplier

weight = 70
activity = 'moderate'
protein_needed = calculate_protein(weight, activity)
print(f"Daily protein intake: {protein_needed}g per day")
```

## Technical Stack

- **Frontend**: Pure HTML5, CSS3, and JavaScript (no build process required)
- **Code Editor**: Custom textarea with syntax handling and Tab key support
- **Python Execution**: Pyodide v0.23.4 (Python 3.11 compiled to WebAssembly)
- **Styling**: Modern CSS with flexbox and custom properties
- **Theme**: Nutri Delight brand colors (#a4d65e green, #ff7f50 orange)

## Getting Started

### Running Locally
1. Clone the repository
2. Open `index.html` in a web browser, or
3. Start a local web server:
   ```bash
   python3 -m http.server 8000
   ```
4. Navigate to `http://localhost:8000`

### Deployment
Simply deploy the `index.html` file to any static web hosting service:
- GitHub Pages
- Netlify
- Vercel
- AWS S3 + CloudFront
- Or any traditional web server

## Browser Compatibility

- **Modern browsers**: Chrome, Firefox, Safari, Edge (latest versions)
- **Python execution**: Requires WebAssembly support (available in all modern browsers)
- **Fallback mode**: Demo mode works even if Python environment fails to load

## File Structure

```
nutri-delight-launch/
├── index.html          # Main landing page with integrated Python IDE
└── README.md          # This file
```

## Design Choices

### Self-Contained Single File
The entire application is contained in a single HTML file for:
- **Easy deployment** - just upload one file
- **Zero dependencies** - no build process or package management
- **Fast loading** - no multiple HTTP requests for local assets
- **Portability** - works offline (after initial CDN load)

### Progressive Enhancement
- Page loads immediately with full UI
- Python environment loads asynchronously in the background
- Demo mode provides functionality even if WebAssembly fails
- Graceful degradation for older browsers

## Future Enhancements

Potential improvements for the Python IDE:
- [ ] Save/load code snippets to local storage
- [ ] Share code via URL encoding
- [ ] Multi-file support for larger projects
- [ ] Package installation (NumPy, Pandas, etc.)
- [ ] Code auto-completion
- [ ] Syntax error highlighting
- [ ] Multiple themes for the editor
- [ ] Export results as PDF or CSV

## Contributing

To contribute to this project:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly in multiple browsers
5. Submit a pull request

## License

This project is part of the Nutri Delight brand materials.

## Support

For issues or questions about the Python IDE feature, please open an issue in the repository.
