# ModernUI Framework Wiki: Metro UI for Windows Forms

## Overview
ModernUI is an extended version of the MetroFramework library that brings the Modern UI (formerly known as Metro UI) design language of Windows 8/10 to traditional .NET Windows Forms applications. This framework transforms conventional WinForms interfaces into modern, aesthetically pleasing applications while maintaining full compatibility with existing Windows Forms development workflows.

## Key Features

### 🎨 **Modern Design Language**
- Implements the clean, typography-focused Metro/Modern UI design principles
- Provides both Light and Dark theme variants (see screenshots in repository)
- Consistent visual styling across all supported controls
- Removes the dated "classic Windows" appearance from WinForms applications

### 🔧 **Comprehensive Control Support**
ModernUI extends and enhances the original MetroFramework with additional controls:

**Extended Controls:**
- MetroRenderer Manager (styles MenuStrip, ToolStrip, ContextMenuStrip)
- DateTime Picker with Modern UI styling
- DataGrid, MessageBox, and PropertyGrid
- Specialized controls: KnobControl, SplitButton, ButtonStyled
- Enhanced ListView with checkbox support (fixed in latest commit)

**Original MetroFramework Controls:**
- Basic form controls: Button, ComboBox, CheckBox, RadioButton
- Navigation elements: TabControl, MetroTile, TrackBar
- Display components: Label, Link, Panel, ProgressBar, ProgressSpinner
- User extensibility through Custom User Control support

**Components:**
- StyleManager for automatic style inheritance across controls
- Themed ToolTip component

### 💻 **Platform & Framework Compatibility**
- **Supported OS:** Windows XP SP1/SP2/SP3 (without Aero Glass), Windows Vista, Windows 7, Windows 8, Windows 10
- **Framework Requirement:** .NET Framework 2.0 and above
- **Primary Language:** C# (100% of codebase)

## Getting Started

### Installation
Since no NuGet packages are published, you'll need to:
1. Clone the repository: `git clone https://github.com/MassimoLoi/ModernUI.git`
2. Add reference to MetroFramework.dll in your project
3. Include the necessary namespaces in your code files

### Basic Usage Example
```csharp
using MetroFramework;
using MetroFramework.Forms;

public class MainForm : MetroForm
{
    private MetroStyleManager styleManager;
    
    public MainForm()
    {
        InitializeComponent();
        
        // Apply Modern UI styling
        styleManager = new MetroStyleManager(this);
        styleManager.Theme = MetroThemeStyle.Light;
        styleManager.Style = MetroColorStyle.Blue;
    }
}
```

## Theming System

### Style Management
The `StyleManager` component automatically propagates selected styles to all ModernUI controls within its scope:
- **Theme:** Light or Dark mode
- **Style:** Color scheme (Blue, Red, Green, etc.)
- **Inheritance:** Child controls automatically inherit parent form styling

### Theme Switching
Applications can dynamically switch between light and dark themes at runtime, providing user preference options similar to modern Windows applications.

## Project Status & History

### Development Timeline
- **Original Project:** MetroFramework by Sven Walter (viperneo), started 2011
- **Extended Version:** ModernUI by Angelo Cresta, 2016
- **Latest Commit:** November 30, 2016 - Fixed ListView CheckBox issue
- **Current Activity:** Limited recent development activity

## Best Practices

### 1. **Consistent Theming**
Use the StyleManager component rather than styling controls individually to ensure visual consistency throughout your application.

### 2. **Control Selection**
Prefer ModernUI-styled controls over standard WinForms controls even when they require slightly different implementation approaches.

### 3. **Form Design**
- Maximize use of MetroPanels for layout structuring
- Utilize MetroTiles for application navigation where appropriate
- Maintain adequate padding and typographic hierarchy

### 4. **Legacy Integration**
For controls not yet supported by ModernUI, consider:
- Creating custom rendered versions
- Using standard controls in non-prominent areas
- Contributing extensions to the project

## Known Limitations & Considerations

### ⚠️ **Development Status**
- Project appears minimally maintained since 2016
- No official releases or versioned packages
- Limited documentation beyond source code

### 🔄 **Compatibility Notes**
- Windows XP support lacks Aero Glass effects
- Some newer Windows 10 UI elements may not be fully represented
- Requires manual DLL reference management (no package manager)

### 🎯 **Suitable Use Cases**
- Modernizing existing WinForms applications
- Internal enterprise applications requiring consistent UI
- Projects targeting multiple Windows versions (XP through 10)
- Scenarios where WPF/UWP migration isn't feasible

## Extending ModernUI

### Custom Control Development
The framework supports creating custom user controls that automatically inherit ModernUI styling. Key considerations:
1. Derive from appropriate MetroFramework base classes
2. Implement proper style inheritance
3. Test with both light and dark themes

### Contribution Potential
While the project shows limited recent activity, the MIT license permits:
- Forking and independent development
- Creating customized versions for specific needs
- Submitting pull requests for bug fixes

## Frequently Asked Questions

**Q: Is this project actively maintained?**  
A: The last commit was in November 2016, suggesting limited recent activity. However, the codebase remains functional for supported use cases.

**Q: How does this compare to the original MetroFramework?**  
A: ModernUI extends the original with additional controls (DataGrid, PropertyGrid, KnobControl, etc.) and fixes specific issues like the ListView CheckBox problem.

**Q: Can I use ModernUI in commercial applications?**  
A: Yes, the MIT license permits use in both open-source and commercial applications with minimal restrictions.

**Q: Are there any samples or demos?**  
A: The repository includes a MetroFramework.Demo project that showcases various controls and their usage.

**Q: How do I handle controls not supported by ModernUI?**  
A: You can either create custom implementations, use standard WinForms controls in less prominent areas, or consider contributing extensions to the project.

## License Information
ModernUI is distributed under the **MIT License** with copyright held by:
- Sven Walter (2011) - Original MetroFramework
- Angelo Cresta (2016) - ModernUI extensions

This permissive license allows modification, distribution, and commercial use with minimal restrictions. Full license text is available in the repository's LICENSE.md file.

## Resources & References
- **Original MetroFramework:** https://github.com/viperneo
- **Source Repository:** https://github.com/MassimoLoi/ModernUI
- **Primary Language:** C# (100%)
- **License:** MIT

---

*Note: This framework provides an effective solution for modernizing Windows Forms applications but may require additional customization for complex scenarios. Consider the project's maintenance status when selecting it for long-term projects.*