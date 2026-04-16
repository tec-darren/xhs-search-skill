# xhs-search

English | [中文](./README.md)

A Claude Code skill for researching topics on Xiaohongshu (Little Red Book). Search notes and comments, perform AI-powered opinion clustering analysis.

## Features

- Search Xiaohongshu notes by keyword
- Fetch note content and comments (including nested replies)
- Filter by time range and deduplicate authors
- Two output modes:
  - `--summary` (default): AI-powered opinion clustering with facts, viewpoints, controversies, and actionable insights
  - `--raw`: Structured raw data for manual analysis

## Requirements

- [Claude Code](https://claude.ai/code) (Pro/Max subscription)
- [opencli](https://github.com/jackwener/opencli) installed (`npm install -g @jackwener/opencli`)
- Chrome extension connected (run `opencli doctor` to verify)
- Logged in to [xiaohongshu.com](https://www.xiaohongshu.com) in Chrome

## Installation

Copy the `SKILL.md` file to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/xhs-search
cp SKILL.md ~/.claude/skills/xhs-search/
```

Verify the skill is recognized by checking if `/xhs-search` appears in Claude Code.

## Usage

```bash
# Basic usage (default: opinion clustering)
/xhs-search Claude code 人脸验证

# Raw data mode
/xhs-search Claude code 人脸验证 --raw

# Expand search range
/xhs-search GPT-5 发布 --days 7 --notes 10

# More comments
/xhs-search Cursor 评测 --comments-limit 50 --top-comments 30
```

## Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `query` | (required) | Search keyword |
| `--days` | 2 | Time range in days |
| `--search-limit` | 20 | Number of search results |
| `--notes` | 5 | Number of notes to fetch details |
| `--comments-limit` | 30 | Comments per note (including replies) |
| `--top-comments` | 20 | Top comments to return per note |
| `--raw` | false | Raw data mode (no AI clustering) |

## Output Example (--summary mode)

```markdown
## Topic: Claude code 人脸验证
Source: 5 notes, 150 comments | Last 2 days

### 📌 Facts
- Claude officially launched identity verification
- Uses Persona Identities for verification

### 💬 Main Opinions
1. **Restricting Chinese users** (62 likes, 5 mentions) ⭐Strong Consensus
   > "They just don't want Chinese users" — User

### ⚔️ Controversies
- Can verification be bypassed? Some claim success with edited IDs

### 💡 Practical Info
- Backup your workflows and memory

### 🎯 Recommendations
- Monitor official announcements
```

## Limitations

- Requires Xiaohongshu login (cookie-based authentication)
- opencli browser extension does not support true parallel execution
- Date precision is day-level only (not hour-level)
- Execution time: ~20-30 seconds for 5 notes

## Author

**tec-darren**

## License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [opencli](https://github.com/jackwener/opencli) - The CLI tool that makes this skill possible
- [Claude Code](https://claude.ai/code) - The AI coding assistant platform
