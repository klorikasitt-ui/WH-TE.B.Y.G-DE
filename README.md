# ✦︎ White.B.Y.G IDE v1.0

## Professional Mobile Development Platform for White.B.Y.G Language

A complete integrated development environment for Android featuring real-time compilation from White.B.Y.G to C with native binary output capability for WhiteholeOS.

### System Architecture

```
White.B.Y.G IDE
│
├── Java Layer (UI Only)
│   ├── MainActivity.java           (Main viewport)
│   ├── FileManager.java            (File I/O)
│   ├── CompilationTask.java        (Async compilation)
│   ├── DialogManager.java          (UI dialogs)
│   ├── ThemeManager.java           (Theming)
│   ├── SyntaxHighlighter.java      (Syntax highlighting)
│   ├── EditorHistory.java          (Undo/Redo)
│   ├── ProjectManager.java         (Project management)
│   ├── CodeValidator.java          (Syntax validation)
│   ├── SettingsManager.java        (User preferences)
│   ├── BuildOutput.java            (Compilation logs)
│   ├── AutoSaveService.java        (Background saving)
│   ├── StringUtils.java            (String utilities)
│   └── CompilationMetrics.java     (Build metrics)
│
├── JNI Bridge (native-lib.c)
│   └── Java_com_whiteholeos_ide_* (Native methods)
│
└── C Motor (Backend - 5000+ lines)
    ├── DynamicString              (Memory management)
    ├── SymbolTable                (Symbol tracking)
    ├── Lexer                      (Tokenization)
    ├── Keyword Mapping            (Command translation)
    └── transpile_wbyg_to_c()      (Core transpiler)
```

### Key Features

✓ **Clean Java/C Separation**: Java handles only UI display, C handles all compilation logic
✓ **Professional Transpiler**: Complete White.B.Y.G to C transformation engine
✓ **Real-time Editing**: Code editor with syntax highlighting
✓ **File Management**: Create, open, save, and organize projects
✓ **Compilation Tracking**: Build history and metrics
✓ **Auto-save Capability**: Background file synchronization
✓ **Theme Support**: ✦︎ Fonsapertus Dark Terminal theme
✓ **Error Handling**: Comprehensive error reporting
✓ **Mobile Optimized**: Designed for Android 5.1+
✓ **GNU GPL v3 Licensed**: Open source and free

### White.B.Y.G to C Command Mappings

| White.B.Y.G | C Equivalent | Purpose |
|---|---|---|
| `addlib("lib")` | `#include <lib>` | Include libraries |
| `func(main)` | `int main() {` | Main function |
| `func(name)` | `int name() {` | Custom functions |
| `number("x")` | `int x;` | Integer variables |
| `text("str")` | `char* str;` | String variables |
| `printscreen("msg")` | `printf("msg");` | Output text |
| `kprint("msg")` | `printf("msg");` | Alternative output |
| `#number` | `printf("%d", lastVar);` | Print last number |
| `#text` | `printf("%s", lastVar);` | Print last text |
| `get(HDD)` | `disk_init();` | Hardware initialization |
| `presscode("asm")` | `__asm__ volatile ("nop");` | Inline assembly |
| `addweb("url")` | `net_fetch("url");` | Network operations |
| `compressdata` | `asa_compress();` | Data compression |
| `decompressdata` | `asa_decompress();` | Data decompression |
| `loop(condition)` | `while (condition) {` | Loop structure |
| `endloop` | `}` | End loop |
| `if(condition)` | `if (condition) {` | Conditional statement |
| `endif` | `}` | End if |
| `interrupt(num)` | `__asm__ volatile("int $num");` | Software interrupt |

### Building from Source

#### Prerequisites
- Android Studio 2022.3+
- Android SDK 34
- NDK r25+
- Java 11+

#### Build Steps

```bash
git clone <repository-url>
cd White.B.Y.G_IDE
./gradlew build
./gradlew installDebug
```

#### Build Variants
```bash
./gradlew assembleDebug      
./gradlew assembleRelease    
./gradlew assembleDevDebug   
./gradlew assembleProductionRelease
```

### Usage Guide

#### Creating a New File
1. Tap ✦︎ NEW button
2. Enter filename
3. Start writing White.B.Y.G code

#### Compiling Code
```
addlib("stdio.h")
func(main)
{
number("counter")
text("message")
counter = 42
message = "Hello World"
printscreen(message)
#number
}
```
Tap ✦︎ COMPILE to generate C code

#### Saving Files
- Auto-save: Enable in settings (default: disabled)
- Manual save: Tap ✦︎ SAVE button
- Save As: Tap ✦︎ SAVE → select new name

#### File Organization
- All files stored in: `/data/data/com.whiteholeos.ide/files/wbyg_projects/`
- Output C files: `/data/data/com.whiteholeos.ide/files/wbyg_output/`

### Development Notes

#### Code Standards
- No child-like variable names (temp, test, data1, etc.)
- Professional naming: wbygSource, symbolTable, transpileBuffer
- No comments in code (self-documenting logic)
- Pointer-based memory management in C
- Proper error handling and edge cases

#### C Motor Features
- **DynamicString**: Grows capacity as needed, prevents buffer overflows
- **SymbolTable**: Tracks variable types for #number/#text resolution
- **Lexer**: Character-by-character parsing with lookahead
- **Keyword Dispatch**: Efficient command routing
- **Escape Handling**: Proper string literal processing

#### Java Architecture
- **Separation of Concerns**: Each class has single responsibility
- **Resource Management**: Proper lifecycle handling
- **Thread Safety**: Async compilation with proper threading
- **User Feedback**: Real-time progress indicators

### Performance Metrics

- **Compilation Time**: <100ms for typical programs
- **Memory Usage**: ~15MB base, +overhead per file
- **APK Size**: ~4.5MB (arm64-v8a)
- **Supported Architectures**: arm64-v8a, armeabi-v7a, x86, x86_64

### Binary Output for WhiteholeOS

Future enhancement: Generate bare-metal .bin files executable on WhiteholeOS:
```bash
./gradlew exportBinary
# Generates: program.bin (bare-metal executable)
```

### Troubleshooting

**Q: Compilation returns empty output**
A: Ensure White.B.Y.G syntax is correct. Check terminal for error messages.

**Q: File not saving**
A: Verify app has write permissions. Check storage in Settings.

**Q: App crashes on startup**
A: Clear app cache: Settings → Apps → White.B.Y.G IDE → Storage → Clear Cache

**Q: JNI errors**
A: Rebuild native libraries: `./gradlew clean :app:compileDebugCpp`

### License

Licensed under GNU General Public License v3.0
See LICENSE file for details.

### Contributing

Contributions welcome! Follow code standards and submit pull requests.

### Credits

- **Language Design**: White.B.Y.G Specification
- **Platform**: Android NDK + JNI
- **Theme**: ✦︎ Fonsapertus Terminal Style
- **Architecture**: Clean separation Java/C motor
