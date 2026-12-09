## A_file_out_of_sight

Easy

+20 XP

A directory listing omits dotfiles unless requested. Inspect the complete manifest and the supplied file contents to recover the hidden note.

listing.txt
```
$ ls
notes.txt  photo.txt

$ ls -a
.  ..  .handoff  notes.txt  photo.txt
```

## Solution

.handoff.txtを見ると書いてある。
```
This is the supplied content of the hidden .handoff file.
flag{look_beyond_the_listing_9eee7cb580}
```
## Flag

```
flag{look_beyond_the_listing_9eee7cb580}```