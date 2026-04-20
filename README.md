# wc-clone

A Python implementation of the Unix `wc` command-line tool. Count bytes, lines, words, and characters in files or from standard input with efficient chunked processing and full UTF-8 support.

## Features

- **Byte counting (`-c`)** — Count total bytes in a file
- **Line counting (`-l`)** — Count number of lines
- **Word counting (`-w`)** — Count number of words (whitespace-separated)
- **Character counting (`-m`)** — Count characters with UTF-8 multi-byte support
- **Default mode** — Count all metrics (lines, words, bytes) when no flags provided
- **stdin support** — Read from standard input when no filename is specified
- **Efficient chunking** — Process large files without loading entire contents into memory

## Installation

Clone the repository:
```bash
git clone https://github.com/Nairvishwa24998/wc-clone.git
cd wc-clone
```

Make the script executable (Linux/macOS):
```bash
chmod +x ccwc
```

## Usage

### Count bytes in a file
```bash
python ccwc -c file.txt
```

### Count lines
```bash
python ccwc -l file.txt
```

### Count words
```bash
python ccwc -w file.txt
```

### Count characters (UTF-8 aware)
```bash
python ccwc -m file.txt
```

### Count all metrics (default)
```bash
python ccwc file.txt
# Output: <lines> <words> <bytes> <filename>
```

### Read from stdin
```bash
cat file.txt | python ccwc -l
```

Pipe data directly without specifying a file:
```bash
cat file.txt | python ccwc
```

## Examples

```bash
# Count bytes in a file
$ python ccwc -c test.txt
Total number of bytes in the file: 12345

# Count lines from stdin
$ cat test.txt | python ccwc -l
Total number of lines in the file: 150

# Get all statistics
$ python ccwc test.txt
150 1200 12345 test.txt

# Multiple flags
$ python ccwc -c -l -w test.txt
Total number of bytes in the file: 12345
Total number of lines in the file: 150
Total number of words in the file: 1200
```

## Implementation Details

### Byte Counting
Counts raw file bytes using 1KB chunks to handle files of any size efficiently.

### Line Counting
Counts newline characters (`\n`) in the file.

### Word Counting
Implements a state machine that tracks word boundaries. Words are separated by whitespace (spaces, tabs, newlines, carriage returns). Handles multiple consecutive whitespace characters correctly.

### Character Counting
UTF-8 aware character counting that properly handles multi-byte sequences:
- Single-byte characters (ASCII): detected by leading `0` bit
- 2-byte characters: detected by `110xxxxx` pattern
- 3-byte characters: detected by `1110xxxx` pattern
- 4-byte characters: detected by `11110xxx` pattern

Continuation bytes (`10xxxxxx`) are tracked to count complete characters only once.

### Chunked Processing
All operations use 1KB chunks to prevent memory overload on large files while maintaining state across chunk boundaries.

## Technical Highlights

- **State machine design** for word counting across chunk boundaries
- **Bit-level UTF-8 parsing** for accurate multi-byte character counting
- **Binary mode file handling** for accurate byte counts
- **Efficient I/O** with configurable chunk sizes

## Requirements

- Python 3.x

## License

This project is open source and available under the MIT License.

## Credits

Implementation of the classic Unix `wc` command as part of the [Coding Challenges](https://codingchallenges.fyi/) project.
