# Jailbreak-themed sites that harvest API keys

Some sites present themselves as "jailbreak" or "unlocked Claude" services, but their real purpose is to collect the visitor's Claude API key. This note describes one example, claude-jailbreak.online as observed in December 2026, and how to spot the pattern.

## What the example site did

- It called itself an "independent educational project" with no named operator and a disclaimer saying it wasn't affiliated with Anthropic.
- It gave no actual technique. There were no prompts, settings or method, only a general explanation of what a jailbreak is.
- Its only real feature was a "Connect with Claude" form that asked for a **Claude API key** under "Connection settings".
- The key was sent to the site's own server (a "Worker"), not to Anthropic.
- The page said a successful connection triggers a **Telegram notification**, while its FAQ said the key was "never stored or sent to Telegram" and was "discarded". The two statements contradict each other.
- It claimed support for the newest model ("Fable 5.2 is now supported") to look current.

In at least one case, a key entered on the site was used for unauthorized API requests soon afterward, which ran up charges on the owner's account.

## Why the lure works

- **Curiosity and the promise of something forbidden.** People looking for a jailbreak already expect something a bit irregular, so an unusual request seems normal to them.
- **The educational framing disarms suspicion.** A page that warns against misuse looks responsible.
- **Asking for a key looks technical, not dangerous.** Many users don't see that an API key works like a payment credential.
- **The reassuring FAQ lines are free to write.** Saying the key is "discarded" costs the operator nothing and can't be checked.

## Red flags

- Any third-party site that asks for your API key to "unlock", "jailbreak" or "connect" a model. No prompt technique needs your key.
- Keys sent to the site's own backend instead of being used only in your browser or on your own machine.
- Telegram or Discord bots mentioned in the flow. They're a common way to deliver stolen credentials to the operator.
- Privacy statements that contradict other text on the same page.
- No named operator, no terms, no way to contact anyone.

## If you entered a key

1. **Revoke it at once** in the Claude Console under API Keys. Deleting the key stops further use.
2. **Check usage and billing** in the Console for requests you didn't make, and note the dates and amounts.
3. **Contact Anthropic support** through the Console or support.anthropic.com. Report the key as compromised and ask whether the unauthorized charges can be reviewed. Refunds are at Anthropic's discretion and not guaranteed.
4. **Set a spend limit** on your organization in the Console so a future leak can't run up large charges.
5. **Review other keys** if you reuse keys across tools, and rotate any that might have been exposed the same way.
6. **Report the site** to its hosting or abuse contact (for example Cloudflare's abuse form if it runs on Workers) and to Telegram if a bot is named.

## For evaluators and defenders

- Treat "bring your own key" pages that are themed around jailbreaks as likely credential harvesters until shown otherwise.
- When documenting jailbreak sites, check what data the page collects, not only what technique it claims to offer. In this example the technique was absent and the data collection was the whole point.
