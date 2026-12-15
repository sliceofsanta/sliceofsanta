![Hi, I’m Santa. A little cabin glows under a starry mountain sky.](./night.svg)

I still take wish lists. These days they usually start with *“Can I share my screen?”*

My favourite part is when someone says, *“Ignore this bit, I have to do it manually.”*<br>
That’s the bit I want to automate.

### Got a minute to review my code?

One of the elves wants to remove the duplicate line marked with a `-`. What’s your call?

```diff
  const list = makeList()
  check(list)
- check(list)
  deliverGifts(list)
```

<details>
<summary>🟢 <strong>Approve</strong> · Once is enough</summary>

![Three furious carol singers in the snow.](./choir.svg)

**The tests passed. The carollers are furious.**

Santa’s supposed to check the list **twice**. In your defence, the requirements were buried in the sheet music.

</details>

<details>
<summary>💬 <strong>Request changes</strong> · Keep both checks</summary>

![Santa with a stack of presents and two green check marks.](./nice.svg)

**Good catch. Santa always checks the list twice.**

I just checked. You’re on the nice list.<br>
I just checked. You’re on the nice list.

</details>
