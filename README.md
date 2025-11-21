# Complete Keyboard Accompliment Flow

An interactive worship chord progression tool featuring piano keyboard visualization, bass guitar fretboard, and comprehensive music theory information.

## 🎹 Features

### Interactive Chord Progressions
- **12 Major Keys**: C, G, D, A, E, B, F#, Db, F, Bb, Eb, Ab
- **8-Chord Pattern**: 1 → 2m → 1/3 → 4 → 5 → 6m → 5/7 → 1
- **Real-time Visualization**: Click any chord to see detailed fingering and theory

### Piano Keyboard Display
- Visual keyboard showing both hands
- Color-coded fingering (blue for left hand, red for right hand, purple for both)
- All notes labeled for easy reference
- Responsive design for all screen sizes

### Bass Guitar Fretboard
- Interactive bass fretboard showing chord tones
- Bass tablature notation
- Root notes highlighted in red
- Chord tones shown in green
- 4-string bass (E, A, D, G) standard tuning

### Music Theory Information
- Roman numeral analysis
- Chord quality (major, minor, suspended, etc.)
- Fingering patterns (1.3.5, 1.4.5, etc.)
- Bass function (tonic, 3rd, 7th)
- Complete note names for all hands

## 🚀 Live Demo

**[Open Live Application](https://johnhinsoniii.github.io/chord-www/)** ← Click to use the app now!

Or download and open `index.html` in any modern web browser.

## 📱 Responsive Design

The application is fully responsive and optimized for:
- **Desktop**: Full-width layout with side-by-side piano and bass
- **Tablet**: Stacked layout with larger touch targets
- **Mobile**: Optimized for portrait and landscape modes
- **Touch Devices**: Enhanced touch interactions and auto-scrolling

## 🎵 Usage

### Select a Key
1. Click any key button (C, G, D, A, E, B, F#, Db, F, Bb, Eb, Ab)
2. The chord progression will update automatically

### View Chord Details
1. Click on any chord in the progression
2. Piano keyboard will show fingering for both hands
3. Bass fretboard will highlight chord tones
4. Detailed theory information appears below

### Keyboard Shortcuts
- **Arrow Left/Right**: Navigate between keys
- **Arrow Up/Down**: Jump to first/last key
- **1-8**: Select chord 1-8 in current progression
- **Tab**: Navigate between interactive elements

## 🎨 Color Guide

- **Blue**: Left hand piano notes
- **Red**: Right hand piano notes
- **Purple**: Notes played by both hands
- **Orange**: Selected chord
- **Green**: Bass root and chord tones

## 🔧 Technical Details

### Technologies Used
- **HTML5**: Semantic markup
- **CSS3**: Modern styling with flexbox and grid
- **JavaScript**: Vanilla JS (no frameworks required)
- **Responsive Design**: Media queries for all screen sizes

### Browser Support
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📊 Chord Pattern

The application uses a common worship progression pattern:

```
I → ii → I/3 → IV → V → vi → V/7 → I
```

### Chord Qualities
1. **I** - Major triad (tonic)
2. **ii** - Minor 11th
3. **I/3** - Major over 3rd (first inversion)
4. **IV** - Suspended 2nd
5. **V** - Suspended 4th
6. **vi** - Minor 7th
7. **V/7** - Add 11th over 7th
8. **I** - Major triad (resolution)

## 🎼 Music Theory Reference

### Fingering Patterns
- **1.3.5**: Root, third, fifth (basic triad)
- **1.4.5**: Root, fourth, fifth (sus4 chord)
- **1.2.5**: Root, second, fifth (sus2 chord)

### Bass Patterns
All bass patterns include:
- Root note (emphasized in red)
- Third
- Fifth
- Octave

## 🛠️ Customization

### Adding New Keys
Edit the `keyProgressions` object in the JavaScript section:

```javascript
const keyProgressions = {
    'YourKey': ['Chord1', 'Chord2', ...],
    // Add more keys here
};
```

### Modifying Chord Patterns
Edit the `chordPattern` array:

```javascript
const chordPattern = [
    { roman: 'I', type: 'M', fingering: '1.3.5', bass: 'Tonic', description: 'Major triad' },
    // Add or modify patterns here
];
```

## 📄 Files

- `index_v9.html` - Main application file (complete, self-contained)
- `README.md` - This documentation file

## 🎯 Use Cases

- **Worship Leaders**: Learn chord progressions in all keys
- **Musicians**: Practice keyboard accompaniment
- **Music Students**: Study music theory and fingering
- **Bass Players**: Learn bass patterns for worship songs
- **Transposition**: Quickly transpose progressions to any key

## 🎓 Learning Resources

### Piano
- Practice each chord in isolation
- Focus on smooth transitions between chords
- Pay attention to left hand bass notes
- Use the fingering patterns provided

### Bass Guitar
- Start with root notes only
- Add chord tones for more complex patterns
- Practice the tablature patterns
- Use the fretboard visualization for reference

### Theory
- Study the roman numeral analysis
- Understand chord functions (tonic, subdominant, dominant)
- Learn the relationship between keys
- Practice identifying chord qualities

## 🤝 Contributing

This is a self-contained HTML application. To contribute:

1. Fork the repository
2. Make your changes to `index_v9.html`
3. Test in multiple browsers
4. Submit a pull request

## 📝 Version History

### v9 (Current)
- Complete 12-key support
- Interactive bass fretboard
- Full responsive design
- Keyboard navigation
- Touch device optimization
- Comprehensive theory information

## 📧 Support

For questions or issues, please open an issue on GitHub.

## 📜 License

MIT License - Free to use for personal and commercial projects.

## 🙏 Acknowledgments

- Designed for worship musicians and music educators
- Built with modern web standards
- Optimized for real-world performance use

---

**Made with ♪ for the worship community**
