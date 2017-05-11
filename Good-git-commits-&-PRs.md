Version control systems exist to hold history, which sounds great, but there's a catch: _you're writing it_! So to help out yourself, other team members, and future maintainers, write it well. I try to follow these rules of thumb:

 1. **One pull request addresses one thing**    
    While fixing an unrelated annoyance in a pull request seems appealing, it makes pull requests more confusing to review. Worse, it holds up those small, simple fixes until the main topic of the PR is approved and reviewed.  
 2. **One commit makes one change**    
    This is hard to define, but aim to keep git commits small and easy to understand. They represent a single step in time towards your solution.
 3. **Explain yourself in PRs**    
    Even if it's only in a sentence, explain your reasoning for the change for the benefit of future readers.
 4. **Write descriptive commit messages**   
    * Begin your commit with a 50-character summary, prefixed as needed with a `section:` describing the area changed.
    * Speak in imperative sentences, as if you're directing the codebase, like "Execute X" or "Add module Y", **not** "Made code execute X" or "Added module Y."
    * After the summary and a blank line, explain your changes and the need for them
    * Wrap the body of the commit at 72 columns
    * Template ([by Tim Pope][1]):

            Capitalized, short (50 chars or less) summary
            
            More detailed explanatory text, if necessary.  Wrap it to about 72
            characters or so.  In some contexts, the first line is treated as the
            subject of an email and the rest of the text as the body.  The blank
            line separating the summary from the body is critical (unless you omit
            the body entirely); tools like rebase can get confused if you run the
            two together.
            
            Write your commit message in the imperative: "Fix bug" and not "Fixed bug"
            or "Fixes bug."  This convention matches up with commit messages generated
            by commands like git merge and git revert.
            
            Further paragraphs come after blank lines.
            
            - Bullet points are okay, too
            
            - Typically a hyphen or asterisk is used for the bullet, followed by a
              single space, with blank lines in between, but conventions vary here
            
            - Use a hanging indent
    * [Good article with more details][1]
 5. **In feature branches, rebase liberally to maintain a clean history**    
    If you made a small mistake in an earlier commit in your feature branch, and fixing it does not deserve a new commit, you can do `git rebase -i the_commit^`, choose to `edit` the commit in question, and `git commit --amend` it as needed.

Ultimately, how you format your commits and pull requests is a matter of personal taste, but please do it with future readers in mind.

[1]: http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html