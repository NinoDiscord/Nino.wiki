> If there is a raid going or locking channels to specific roles? Nino covers that with the `lockdown` command.
>
> Oooh! What does it do?
>
> It lockdowns specific channels to specific roles.

## x!lockdown <channels> <--roles>

> Lockdowns a channel from specific roles

### Arguments

- channels: [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) - An array of strings splitted by `,` to lockdown more then 2 channels or lockdown a current channel

### Flags

- roles: [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)<[String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)> - An array of strings splitted by `,` to let the roles talk in the channel, useful for adminstrators or moderators