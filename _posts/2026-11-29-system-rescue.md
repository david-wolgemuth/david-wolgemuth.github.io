---
layout: post
title:  Rescuing my Homelab
date:   2026-11-29
tags: linux backup-and-restore
---

I've been learning a lot of old Linux-y concepts and tools this past week.

My homelab died.

Some quick background on my homelab:

It's a small "Think Center" box that I bought used off ebay earlier this year. 

I host an ai coding agent on it that I connect to from my phone, over cloudflare tunnel
(note to self - add a link to 'warehouse')

I was vibing a game in the evening (again - add link), but in the morning I couldn't connect.  Turned it off and back on... still no connections, and I couldn't even find it at all on my local network.

Time to dig out the the monitor and keyboard I pull out when I need to do something I can't do via SSH...

```
Error reading block 18876550...
The root filesystem on /dev/nvme0nn1p2 requires a manual fsck
BusyBox v1.37.0 Debian
(inittramfs)
```

todo - image

That doesn't sound good...

Looked into it, and as I suspected, this means the drive got corrupted

<details class="ai-generated"></details>

<div style="">
  
_aside - this is a good time to talk about AI.  this whole process I was taking photos of screen and sending to a chatbot. which is great because that means everything here was captured!

but, both at work and here in my blog i've been struggling through the how to get "the best of AI" without losing my own voice, flawed though it may be...  

a comprimise here is to add in `<details class="ai-generated">` sections that can provide details about this, and be a layer on top, rather than restructure completely.

</div>

I still had debian on a bootable thumbdrive, figured I'd give it a try to connect to the other drive,
Went through the good ol' "press f12 to enter boot menu", then "execute a shell" ("boot" rather than install)

And BusyBox is up,

todo - image

I could see the volume, but could not mount it. w/ big scary looking error page:

```
Error reading Release file
```

todo - image

I guess the warning message i glossed over when booting about not being able to "detect and mount installation media" was important. 

<details class="ai-generated"></details>

My chatbot suggested rather than the base debian, use a specific distro purpose built for this:
https://www.system-rescue.org/

Plain html styling and a penguin? looks good to me.

<details class="ai-generated"></details>

Installed and went to boot it up,
but saw "Secure Boot Violation"

todo - image

I had to disable secure boot (reminder to self - once i've finished all this - turn secure boot back on, LOL!)

<details class="ai-generated"></details>

And here we go, we're in system rescue!

todo - image

(After a few mistypes) I finally mounted the old drive.  Relief...

Mounted my expansion drive, and started to rsync over my home directory.  It looked like it would take 150GB of my remaining 500GB, so should be no problem.
Started the rsync, and went to bed.

<details class="ai-generated"></details>

---

Next day when i checked... rsync failed, because it ran out of space.

What? I had plenty of space?

Plugged in the expansion drive to laptop to see what had happened,

 I was tired of sitting at the physical box (it's on the floor in my basement) and I wanted my coding agent to dig into this (I was losing patience)
So I enabled SSH, and took my laptop to the couch.

<details>coding agents running commands over ssh</details>

and coding agent's theory is that due to difference in formats. (ext4 v exfat , iirc?)
small files on one drive only take 4KB minimum space, whereas each small file on expansion takes minimum 128KB.

<details></details>

Node modules, Venvs, Docker image caches -- all blew up 

rm-ed those from the expansion, and re rsynced, this time excluding those.

Can now breath easy - all backed up.

---

Now, the question of what to do about my homelab.

(and before i go too much further reader, i haven't decided yet)

Popped out the SSD to see what type I would need to purchase

todo - image

Buying a new SSD would be $100 or so.  Not that big of a deal, but I'm cheap, like really cheap.

I purchased the original used, because this is strictly for hobby and learning.  So I am wondering, can I "repair" the SSD.

If I wipe it, and run `fcsk` on it, I could continue using this.  I wanted to see the health of it.

At this point my coding agent is doing all the work - so I don't remember the exact cmd it ran, but it determined that this drive had already gone 130% its "expected life".
I was a little shocked - as it is only 3 years old - the prev owner must have been using it hard I guess

<details></details>

Still determined to be cheap,
I've had another HHD for over a decade, and there's a free SATA slot!

Since it's an old drive, 

todo - image

I'm going to run `smartctl` to do a deep check of its health, and make sure this isn't a terrible idea. (it probably is)

<details></details>

This^ takes a long time, so I won't be finishing today.
The intention will be, once I have formatted it and installed the new OS on that, to get a proper daily sync going to an external drive, so I don't really care if it dies in the next year.  (that just means i get to start from a clean slate on a new linux distro!)

And that is where I leave you for now.
