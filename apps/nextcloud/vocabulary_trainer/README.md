# Vocabulary Trainer for Nextcloud

Vocabulary Trainer helps you organize vocabulary in your Nextcloud account. Create a collection for a language pair, then add word pairs to it. Collections are private to your account.

## Using the app

1. Open **Vocabulary Trainer** from the Nextcloud app navigation.
2. Choose **Add collection** and enter a collection name, source and target languages, and the number of study boxes. Type part of a language name (for example, `engl`) or its BCP 47 tag to find a suggestion, or enter a custom label for a non-language learning topic. Selecting a suggestion saves its tag (for example, `en`); the app uses `Intl.DisplayNames` to show the language name in the interface language.
3. Select a collection by clicking its title to open its collection view.
4. Add word pairs with a source word or phrase and its translation. Notes are optional.
5. Use **Save and add another** to keep entering pairs without closing the dialog.
6. Choose **Start learning** in a collection to select a translation direction, question mode, and which pairs to practice. Automatic sessions include new and due pairs; targeted sessions can focus on new pairs, a box, an error-rate threshold, or pairs not practiced for a selected number of days.
7. Type answers or choose from multiple-choice options. Multiple choice and mixed modes require at least 11 matching pairs. You can optionally set a response time limit or leave it unlimited. An unanswered timeout is recorded as incorrect.
After each answer, the result stays visible for your chosen delay (five seconds by default) before the next question. Use the pin button to pause or resume either timer, or click the card outside its controls to move to the next step early.
8. Edit individual pairs or select several to move them to another collection or delete them.

Correct answers move a pair up one study box; incorrect answers return it to the first box. Reviews are scheduled at increasing intervals. Automatic sessions ask new pairs first and then due reviews; when no reviews are due, not-yet-due reviews are included after new pairs. Collection cards show normalized learning progress, and each collection dashboard shows its pair and box counts, answer accuracy across both translation directions, and per-direction box distribution. Select a box to filter the displayed pairs.

## Your data and privacy

Collections and word pairs are stored in the Nextcloud instance where the app is installed. The app scopes collection operations to the signed-in account; another user cannot access your collections through the app.

For installation, testing, API details, and other contributor information, see the [development manual](../../../docs/development.md).
