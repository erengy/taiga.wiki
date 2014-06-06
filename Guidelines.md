So you want to contribute to Taiga, and wondering how? Here's how!

First of all, I'm in desperate need for someone to review the codebase in order to point out any non-obvious mistakes and possible improvements. I try my best at learning new things and applying best practices, but I can only go so far by myself. If you're a seasoned programmer experienced in C++, here I am, begging for your help (see the [development branch](https://github.com/erengy/taiga/tree/develop) for the most up-to-date source code).

While I do have high standards, you don't need to be an expert in order to contribute to Taiga. You can always fix an annoying bug or add a small but convenient feature. If you've come here for a bullet list of guidelines, I won't leave you hanging: 

- Keep things simple. Tend to the codebase rather than polluting it.
- Do it properly. Don't settle with the first solution that comes to your mind.
- Make sure the solution you're going to provide doesn't exist in the codebase in another form.
- If the change you'd like to make involves the UI, it's probably better to ask about it first.
- It's not okay to turn something into a user setting just because you can't make up your mind.
- Don't overthink as I do, though. It's bad for your health.
- Feel free to ask about anything!

In terms of code style, Taiga follows Google's [C++ Style Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml), for the most part. Some rules are bent depending on the situation or my personal preference. The key points are consistency and clarity.

You should know that it's okay even if you don't write a single line of code, or write pseudocode to convey an idea. The most important thing is the design of your solution, rather than its representation in a certain language.

For those who feel up for a challenge, here's a list of goals that we may reach together with your help:

### Short-term goals

- ~~Add support for different anime library services~~
- Figure out how to synchronize with multiple services (i.e. matching IDs, handling inconsistencies)
- Fix web browser detection
- Add manga library management, and pave the way for other kinds of media
- Improve file management by indexing root anime folders in a separate thread
- Study lexical analysis and refactor recognition engine ([in progress](https://github.com/erengy/anitomy))
- Write unit tests
- Further separate UI code from application logic
- i18n, L10n, and other cool numeronyms

### Long-term goals

- Find better alternatives to scripting and torrent filters, as they're the worst offenders in terms of user friendliness
- Design a plugin system, convert anything that's not supposed to be a core feature to a plugin
- Consider using a signal-slot implementation, or implement observer pattern in another way
- Switch to a cross-platform framework, most likely to Qt
- Design a better UI
- Support Linux, Mac and, possibly, mobile platforms