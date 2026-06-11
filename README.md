![ccnap_resize](https://github.com/user-attachments/assets/0cb6200c-c304-42fa-ad0f-fa68fa0c4fac)

# Exam Autowin

Exam Autowin is a browser extension that shows answer suggestions on supported quiz review pages. It can look up answers from your own Supabase `question_answers` table and, when manually requested by the user, use GitHub Models as an optional AI fallback.

## What Does It Do?
- **Supports** Cisco NetAcad, Microsoft Forms review pages, and Elok UGM/Moodle quiz pages.
- **Reads** quiz question text and answer options from supported pages.
- **Looks up** matching answers from Supabase.
- **Displays** suggestions directly below each question.
- **Provides** an optional manual AI fallback button when no matching database answer is found.
- **Tracks** local GitHub Models usage information, such as remaining requests/tokens and cooldown time.

This will allow you to:
- **Saves time:** No more copying and pasting questions into AI chatbots or searching for answers manually.
- **Uses your own data:** Answers come from your Supabase database.
- **Works with dynamic content:** MutationObserver helps the extension adapt to supported pages that load questions dynamically.
- **User-friendly:** Clean UI, easy setup, and one-click operation.
> Disable this plugin if you don't want see the answer and answering the question on your own which is a good thing instead of using this tool.

## Technologies Used
- **JavaScript (ES6+)**
- **Chrome Extensions API (Manifest V3)**
- **Shadow DOM and MutationObserver** for monitoring changes from dynamic pages and scraping
- **Supabase REST API** for answer lookup
- **GitHub Models API** for optional manual AI fallback

## How to Install and Use
1. **Clone or Download** this repository.
2. **Create the Supabase table:**
   - Run `supabase_seed.sql` in the Supabase SQL Editor.
3. **Load the Extension in Chrome:**
   - Go to `chrome://extensions/`.
   - Enable "Developer mode" (top right).
   - Click "Load unpacked" and select the project folder.
4. **Use the hardcoded test Supabase settings:**
   - Click the extension icon.
   - Supabase settings and GitHub Models tokens are currently configured in `api.js`.
5. **Use on supported pages:**
   - Navigate to a supported quiz/review page.
   - Use **Alt+Shift+Q** to process suggestions on the current page.
   - If no database match is found, click the search icon to manually ask the configured AI model.
   - Use the popup to select the active GitHub Models API key and view usage remaining.

## How It Works
- **Content Scripts:** Injected into supported quiz pages, they detect and scrape questions from the page.
- **Batching:** All questions are matched against rows fetched from Supabase, reducing repeated network calls.
- **Manual AI Fallback:** If Supabase has no matching answer, the user can manually send the selected question and answer options to GitHub Models.
- **MutationObserver:** Watches for changes in the quiz area and updates suggestions when needed.
- **Multi-Answer Support:** Store multiple answers separated by ` /// ` and the UI displays them as a list.

## Privacy Policy
This extension reads quiz question text, answer options, and related page content only on supported quiz or review pages in order to provide answer suggestions.

The extension uses Supabase to look up saved answers. When the user manually clicks the AI search button, the selected question and answer options may be sent to GitHub Models to generate an answer suggestion. The extension does not automatically send every page to AI.

The extension stores local settings in Chrome storage, including the selected API key slot, AI request status, and GitHub Models usage information such as remaining requests, remaining tokens, cooldown time, and the last request token usage.

The extension does not collect names, email addresses, passwords, payment information, health information, location data, browsing history, personal communications, keystrokes, mouse position, or scroll activity. The extension does not sell user data, does not use user data for advertising, and does not use user data to determine creditworthiness or for lending purposes.

User data is used only for the extension's single purpose: showing answer suggestions on supported quiz review pages using database lookup and optional manual AI fallback.

## Security Notes
- The current setup may hardcode a Supabase anon key and GitHub Models token in `api.js`.
- Do not put a Supabase service-role key in a browser extension.
- Do not publish a package with private API keys unless you understand that browser extension code can be inspected by users.

## Planned Improvements
- **Support for More Question Types:**
  - Add detection and AI support for fill-in-the-blank, drag-and-drop, matching, and other interactive or open-ended question formats.
  - Improve answer extraction and display for these new types.
- **Improved Question Auto-Detection:**
  - Make the question/answer scraping logic more robust to handle a wider variety of NetAcad layouts and future changes.
  - Expand compatibility to similar e-learning platforms with different DOM structures.
- **Smarter Lookup:**
  - Add aliases or normalized question columns for better matching accuracy.
- **User Feedback and Customization:**
  - Allow users to report missed questions or suggest improvements directly from the extension.
- **Visiblity**
  - Gives the ability for the user to show or not show the answer.

## Examples
![Screenshot 2025-06-04 224057](https://github.com/user-attachments/assets/04809880-60f5-4e72-a66a-5412529b1d81)

![Screenshot 2025-06-04 224126](https://github.com/user-attachments/assets/53845149-6347-42cc-88c6-096f35fd7d88)


## Contributing
Pull requests and suggestions are welcome! Please open an issue or PR for bug fixes, improvements, or new features.

## License
MIT License. See [LICENSE](LICENSE) for details. 
