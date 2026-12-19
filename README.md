main versiyasi


Git laboratoriya ishi — merge va rebase usullari.

git rebase main joriy branch commitlarini main uchiga ko'chiradi — tarix chiziqli bo'ladi. Konfliktda: tuzatish, git add, git rebase --continue.

## Asosiy buyruqlar

```bash
git switch feature && git rebase main
git switch main && git merge feature   # Fast-forward
git switch topic && git rebase main    # CONFLICT
git add README.md && git rebase --continue
```

## Tarix

```
* d55ce3a topic: README o’zgardi
* 9b5d653 main: README o’zgardi
* 9c58196 feature: B
* ca2c942 feature: A
* 6feef90 main: M
* 7a35d52 Initial commit
```
