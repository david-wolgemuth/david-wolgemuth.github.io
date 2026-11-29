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

<pre><code>Error reading block 18876550...
The root filesystem on <del>/dev/nvme0nn1p2</del> <span class="correction">/dev/nvme0n1p2</span> requires a manual fsck
BusyBox v1.37.0 Debian
<del>(inittramfs)</del> <span class="correction">(initramfs)</span></code></pre>

<figure class="rescue-photo">
  <a href="{{ '/assets/images/system-rescue/nvme-boot-error.jpg' | relative_url }}"><img src="{{ '/assets/images/system-rescue/nvme-boot-error.jpg' | relative_url }}" width="1440" height="1084" loading="lazy" decoding="async" alt="The boot console reports repeated NVMe medium errors before dropping to the initramfs shell."></a>
  <figcaption>The boot failure on the basement monitor. The NVMe read errors are above the fsck prompt.</figcaption>
</figure>

That doesn't sound good...

Looked into it, and as I suspected, this means the drive got corrupted

<details class="ai-generated rescue-callout">
  <summary><span class="rescue-ai-label"><span aria-hidden="true">🤖</span> AI field notes</span><span>Why the boot error pointed to the SSD</span></summary>
  <div class="rescue-callout-body">
    <p>The last line asks for <code>fsck</code>, but the lines above it explain why the check stopped. The NVMe controller reported a critical medium error on reads. The kernel then reported an I/O error on the ext4 root partition, and the automatic check exited with status 4, meaning it left errors uncorrected. BusyBox in the initramfs is the early-boot shell you get when the system can’t continue to its root filesystem.</p>
    <p>On a drive that still holds the only copy of important files, the order matters. A repair can rewrite filesystem metadata while the underlying device is still returning read errors. Booting another system let David mount the filesystem read-only and copy the important projects before attempting repairs. <a href="https://manpages.debian.org/unstable/e2fsprogs/e2fsck.8.en.html">Debian’s e2fsck manual</a></p>
  </div>
</details>

<div style="">
  
_aside - this is a good time to talk about AI.  this whole process I was taking photos of screen and sending to a chatbot. which is great because that means everything here was captured!

but, both at work and here in my blog i've been struggling through the how to get "the best of AI" without losing my own voice, flawed though it may be...  

a comprimise here is to add in `<details class="ai-generated">` sections that can provide details about this, and be a layer on top, rather than restructure completely.

</div>

I still had debian on a bootable thumbdrive, figured I'd give it a try to connect to the other drive,
Went through the good ol' "press f12 to enter boot menu", then "execute a shell" ("boot" rather than install)

And BusyBox is up,

<figure class="rescue-photo">
  <a href="{{ '/assets/images/system-rescue/debian-busybox.jpg' | relative_url }}"><img src="{{ '/assets/images/system-rescue/debian-busybox.jpg' | relative_url }}" width="1440" height="1084" loading="lazy" decoding="async" alt="A blue Debian installer screen with a BusyBox shell across the bottom."></a>
  <figcaption>A second BusyBox prompt, this time inside the Debian installer.</figcaption>
</figure>

I could see the volume, but could not mount it. w/ big scary looking error page:

```
Error reading Release file
```

<figure class="rescue-photo">
  <a href="{{ '/assets/images/system-rescue/debian-release-error.jpg' | relative_url }}"><img src="{{ '/assets/images/system-rescue/debian-release-error.jpg' | relative_url }}" width="1440" height="1084" loading="lazy" decoding="async" alt="A red Debian installer screen says Error reading Release file."></a>
  <figcaption>The Debian installer could not read the installation media’s Release file.</figcaption>
</figure>

I guess the warning message i glossed over when booting about not being able to "detect and mount installation media" was important. 

<details class="ai-generated rescue-callout">
  <summary><span class="rescue-ai-label"><span aria-hidden="true">🤖</span> AI field notes</span><span>Why the Debian stick could see the disk but couldn’t mount it</span></summary>
  <div class="rescue-callout-body">
    <p>The ThinkCentre’s F12 menu chooses a boot device. The GRUB menu on the installed drive chooses a kernel on that same drive. Choosing an older kernel there would still send Debian back to the same root partition. F12 got David to the installer USB and its own BusyBox shell.</p>
    <p>The installer could list the NVMe partition, but the attempt to mount ext4 returned <code>No such device</code>. Listing a block device and having the filesystem driver available are separate steps. The later <em>Error reading Release file</em> came from Debian’s installation-media check. It concerned the installer’s own package metadata and left the recovery attempt in a minimal environment. SystemRescue gave David a working shell with the storage tools already available. <a href="https://d-i.debian.org/doc/installation-guide/en.arm64/ch08s06.html">Debian’s rescue-mode guide</a></p>
    <figure class="rescue-photo">
      <a href="{{ '/assets/images/system-rescue/thinkcentre-boot-menu.jpg' | relative_url }}"><img src="{{ '/assets/images/system-rescue/thinkcentre-boot-menu.jpg' | relative_url }}" width="1440" height="1084" loading="lazy" decoding="async" alt="The Lenovo Startup Device Menu lists the internal drive and USB boot choices."></a>
      <figcaption>The F12 startup menu chooses which device to boot.</figcaption>
    </figure>
  </div>
</details>

My chatbot suggested rather than the base debian, use a specific distro purpose built for this:
https://www.system-rescue.org/

Plain html styling and a penguin? looks good to me.

<details class="ai-generated rescue-callout">
  <summary><span class="rescue-ai-label"><span aria-hidden="true">🤖</span> AI field notes</span><span>What a dedicated rescue USB brings to the job</span></summary>
  <div class="rescue-callout-body">
    <p>SystemRescue boots its own Linux environment from removable media. It comes with tools for three different jobs. <code>smartctl</code> reads a drive’s health report, <code>rsync</code> copies files you can still reach, and GNU <code>ddrescue</code> images a device or partition while working around unreadable regions. An image keeps the filesystem structure available for a later repair attempt on a copy.</p>
    <p>Here the home directory was readable enough to copy the highest-priority projects first. That got those files off the SSD before asking it to read the rest of the tree. <a href="https://www.system-rescue.org/System-tools/">SystemRescue tool list</a></p>
  </div>
</details>

Installed and went to boot it up,
but saw "Secure Boot Violation"

<figure class="rescue-photo">
  <a href="{{ '/assets/images/system-rescue/secure-boot-violation.jpg' | relative_url }}"><img src="{{ '/assets/images/system-rescue/secure-boot-violation.jpg' | relative_url }}" width="1440" height="1084" loading="lazy" decoding="async" alt="A firmware dialog says Secure Boot Violation and Invalid signature detected."></a>
  <figcaption>The firmware rejected the SystemRescue USB before Linux started.</figcaption>
</figure>

I had to disable secure boot (reminder to self - once i've finished all this - turn secure boot back on, LOL!)

<details class="ai-generated rescue-callout">
  <summary><span class="rescue-ai-label"><span aria-hidden="true">🤖</span> AI field notes</span><span>What Secure Boot was checking</span></summary>
  <div class="rescue-callout-body">
    <p>UEFI Secure Boot checks the signature of the bootloader against the firmware’s trust policy. The SystemRescue USB reached that check and the ThinkCentre refused its signature, so the error appeared before SystemRescue could load. Disabling Secure Boot in setup let the USB start. The setting applies to subsequent boots too, which is why there’s a reminder above to turn it back on after the rescue.</p>
    <p>After changing the setting, David picked the USB again and used the default SystemRescue entry. The menu also had an option that would hand booting back to the installed Linux system, which would have put him right back at the failed root partition. <a href="https://www.system-rescue.org/manual/Booting_SystemRescue/">SystemRescue boot guide</a> · <a href="https://forums.system-rescue.org/t/cannot-boot-into-systemrescue-with-secure-boot-enabled/42">SystemRescue maintainer on Secure Boot</a></p>
    <figure class="rescue-photo">
      <a href="{{ '/assets/images/system-rescue/systemrescue-boot-menu.jpg' | relative_url }}"><img src="{{ '/assets/images/system-rescue/systemrescue-boot-menu.jpg' | relative_url }}" width="1440" height="1084" loading="lazy" decoding="async" alt="The SystemRescue boot menu highlights Boot SystemRescue using default options."></a>
      <figcaption>The default USB boot option appears after changing the firmware setting.</figcaption>
    </figure>
  </div>
</details>

And here we go, we're in system rescue!

<figure class="rescue-photo">
  <a href="{{ '/assets/images/system-rescue/systemrescue-shell.jpg' | relative_url }}"><img src="{{ '/assets/images/system-rescue/systemrescue-shell.jpg' | relative_url }}" width="1440" height="1084" loading="lazy" decoding="async" alt="The SystemRescue text console shows the welcome message and a root shell."></a>
  <figcaption>The SystemRescue shell, where the disks finally mounted.</figcaption>
</figure>

(After a few mistypes) I finally mounted the old drive.  Relief...

Mounted my expansion drive, and started to rsync over my home directory.  It looked like it would take 150GB of my remaining 500GB, so should be no problem.
Started the rsync, and went to bed.

<details class="ai-generated rescue-callout">
  <summary><span class="rescue-ai-label"><span aria-hidden="true">🤖</span> AI field notes</span><span>How the failing disk was mounted without replaying its journal</span></summary>
  <div class="rescue-callout-body">
    <p>The internal NVMe’s ext4 partition was the source and the exFAT Expansion drive was the destination. <code>ro</code> requests a read-only mount, and <code>noload</code> keeps ext4 from replaying its journal. Journal replay can otherwise write to a volume even during a read-only mount. Skipping it can expose an inconsistent filesystem, which is one reason the goal at this point was to get reachable files off the disk. <a href="https://cdn.kernel.org/doc/html/latest/admin-guide/ext4.html">Linux ext4 mount options</a></p>
    <pre><code>mount -t ext4 -o ro,noload /dev/nvme0n1p2 /mnt/src
mount /dev/sda2 /mnt/dst
df -h /mnt/dst</code></pre>
    <p>Those were this machine’s device names at the time. The filename <code>/dev/sda2</code> was confirmed from the Expansion label. The initial <code>df -h</code> showed <strong>542 GiB available</strong>, and the source’s filesystem later reported about 193 GiB used overall. Those numbers compare space on two different filesystems. The apparent fit turned out to be misleading.</p>
    <figure class="rescue-photo">
      <a href="{{ '/assets/images/system-rescue/expansion-mounted.jpg' | relative_url }}"><img src="{{ '/assets/images/system-rescue/expansion-mounted.jpg' | relative_url }}" width="1440" height="976" loading="lazy" decoding="async" alt="The shell shows the Expansion mounted at /mnt/dst with 542G available."></a>
      <figcaption>Both disks were mounted, and the Expansion reported 542 GiB free before the copy.</figcaption>
    </figure>
  </div>
</details>

---

Next day when i checked... rsync failed, because it ran out of space.

What? I had plenty of space?

Plugged in the expansion drive to laptop to see what had happened,

 I was tired of sitting at the physical box (it's on the floor in my basement) and I wanted my coding agent to dig into this (I was losing patience)
So I enabled SSH, and took my laptop to the couch.

<details class="ai-generated rescue-callout">
  <summary><span class="rescue-ai-label"><span aria-hidden="true">🤖</span> AI field notes</span><span>coding agents running commands over ssh</span></summary>
  <div class="rescue-callout-body">
    <p>The monitor and keyboard got SystemRescue onto the network. Once SSH was up, the laptop became a remote terminal into the ThinkCentre. The coding agent used the same connection to inspect mounts, check copy logs and run commands on the rescue box. The transfer itself ran between disks plugged into the ThinkCentre, so the backup data didn’t have to travel over Wi-Fi.</p>
    <p>A shared <code>tmux</code> session made the work visible from either terminal. The agent ran commands in a named window that David could switch to and watch. If the laptop’s SSH connection dropped, a copy running inside <code>tmux</code> could keep going, and reconnecting picked up the same session. <a href="https://github.com/tmux/tmux/wiki/Getting-Started">tmux getting started guide</a></p>
  </div>
</details>

and coding agent's theory is that due to difference in formats. (ext4 v exfat , iirc?)
<del>small files on one drive only take 4KB minimum space, whereas each small file on expansion takes minimum 128KB.</del> <span class="correction">A 4 KiB ext4 block versus a 128 KiB exFAT cluster illustrates how the same small files could take much more space. The Expansion’s exact cluster size wasn’t measured in the rescue notes.</span>

<details class="ai-generated rescue-callout">
  <summary><span class="rescue-ai-label"><span aria-hidden="true">🤖</span> AI field notes</span><span>How a tiny file can take up 32 times the disk space</span></summary>
  <div class="rescue-callout-body">
    <p>A 1 KiB file still needs a full allocation unit. On a filesystem with 4 KiB blocks that’s 4 KiB. On a volume with 128 KiB clusters it’s 128 KiB. Multiply by a million small files and the same payload can occupy about 3.8 GiB or 122 GiB, before counting filesystem metadata. Allocation sizes depend on how the volumes were formatted. <a href="https://learn.microsoft.com/en-us/windows/win32/fileio/exfat-specification">Microsoft’s exFAT specification</a></p>
    <p>The biggest clue on this copy was rootless Docker’s <code>containerd</code> snapshots. One contained a whole <code>nixpkgs</code> tree full of small files. Plain <code>rsync -rt</code> also copies each hardlinked pathname as a separate file, and exFAT has no hardlinks to preserve. Together these explain how the same bytes could demand far more space at the destination. The rescue notes don’t measure each effect individually. <a href="https://download.samba.org/pub/rsync/rsync.1">rsync manual</a></p>
  </div>
</details>

Node modules, Venvs, Docker image caches -- all blew up 

rm-ed those from the expansion, and re rsynced, this time excluding those.

Can now breath easy - <del>all backed up.</del> <span class="correction">the home-directory rescue was finished, with eight files rsync couldn’t update.</span>

<details class="ai-generated rescue-callout">
  <summary><span class="rescue-ai-label"><span aria-hidden="true">🤖</span> AI field notes</span><span>What the second rsync pass got off the drive</span></summary>
  <div class="rescue-callout-body">
    <p>The retry skipped regenerated dependencies, virtual environments, caches, and Docker data. The sweep also skipped two bulky archive and backup folders whose existing copies were kept separately. Git directories and coding-agent sessions stayed in scope. Keeping Docker image layers is usually unnecessary for a rebuild, but databases and other persistent volumes can hold the only copy of app data and need their own backup.</p>
    <p>The last pass transferred <strong>119,729 regular files</strong> and about <strong>8.06 GB</strong> of data. It ended with rsync code <strong>23</strong>, a partial transfer. NVMe read errors prevented updates to six application logs and two files from a local PostgreSQL database David didn’t need. This copy mode skipped symlinks and special files. The Expansion had <strong>303 GiB free</strong> when the sweep ended and was cleanly unmounted. <a href="https://download.samba.org/pub/rsync/rsync.1">rsync options and exit codes</a></p>
  </div>
</details>

---

Now, the question of what to do about my homelab.

(and before i go too much further reader, i haven't decided yet)

Popped out the SSD to see what type I would need to purchase

<figure class="rescue-photo">
  <a href="{{ '/assets/images/system-rescue/samsung-nvme.jpg' | relative_url }}"><img src="{{ '/assets/images/system-rescue/samsung-nvme.jpg' | relative_url }}" width="1440" height="1084" loading="lazy" decoding="async" alt="An M.2 SSD held in place by a blue clip, with its identifying label obscured."></a>
  <figcaption>The Samsung 256 GB M.2 NVMe drive on the underside of the ThinkCentre.</figcaption>
</figure>

Buying a new SSD would be $100 or so.  Not that big of a deal, but I'm cheap, like really cheap.

I purchased the original used, because this is strictly for hobby and learning.  So I am wondering, can I "repair" the SSD.

If I wipe it, and run <del><code>fcsk</code></del> <span class="correction"><code>fsck</code></span> on it, <del>I could continue using this.</del> <span class="correction">I could check a filesystem, but that wouldn’t restore the SSD’s endurance.</span>  I wanted to see the health of it.

At this point my coding agent is doing all the work - so I don't remember the exact cmd it ran, but it determined that this drive had already gone <del>130% its "expected life"</del> <span class="correction">through 135% of its estimated endurance</span>.
I was a little shocked - as it is only 3 years old - the prev owner must have been using it hard I guess

<details class="ai-generated rescue-callout">
  <summary><span class="rescue-ai-label"><span aria-hidden="true">🤖</span> AI field notes</span><span>What 135% means on the Samsung SSD</span></summary>
  <div class="rescue-callout-body">
    <p><code>smartctl -a /dev/nvme0n1</code> pulled the Samsung’s health report. The <strong>Percentage Used</strong> field is the manufacturer’s estimate of how much flash endurance the drive has consumed. The scale can go past 100. It measures estimated wear, so it can’t tell you how many days of service are left. <a href="https://www.nvmexpress.org/wp-content/uploads/NVM-Express-1_4c-2021.06.28-Ratified.pdf">NVMe specification</a></p>
    <p>The stronger evidence was the <strong>degraded reliability</strong> warning and the unrecovered reads that showed up during both boot and rsync. The 256 GB drive also reported about <strong>277 TB of host writes</strong> and <strong>14,472 power-on hours</strong>, roughly 603 days. Most of those hours predate David’s three months with the machine. The lifetime write counter gives no dates, so it can’t say who generated most of the writes.</p>
    <p>Formatting can make a fresh filesystem and an erase can clear data. The flash has still lived through the same write cycles afterward. A successful wipe or a test pass would leave the worn flash and the previous read failures relevant to any decision about reusing it.</p>
  </div>
</details>

Still determined to be cheap,
I've had another <del>HHD</del> <span class="correction">HDD</span> for over a decade, and there's a free SATA slot!

Since it's an old drive, 

<figure class="rescue-photo">
  <a href="{{ '/assets/images/system-rescue/thinkcentre-drive-bay.jpg' | relative_url }}"><img src="{{ '/assets/images/system-rescue/thinkcentre-drive-bay.jpg' | relative_url }}" width="1440" height="1084" loading="lazy" decoding="async" alt="The open ThinkCentre with its black drive tray beside the silver heatsink."></a>
  <figcaption>The ThinkCentre’s empty 2.5-inch drive tray, where the Toshiba could go.</figcaption>
</figure>

I'm going to run `smartctl` to do a deep check of its health, and make sure this isn't a terrible idea. (it probably is)

<details class="ai-generated rescue-callout">
  <summary><span class="rescue-ai-label"><span aria-hidden="true">🤖</span> AI field notes</span><span>What the extended SMART tests say about the two old hard drives</span></summary>
  <div class="rescue-callout-body">
    <p><code>smartctl -a</code> reports the drive’s current health and history, and <code>smartctl -t long</code> asks its firmware to start an extended self-test. The terminal can disconnect while the drive keeps testing. Later, <code>smartctl -c -l selftest</code> shows the status and the test log. A clean health summary and a completed extended test provide different evidence. <a href="https://manpages.debian.org/unstable/smartmontools/smartctl.8.en.html">smartctl manual</a></p>
    <ul>
      <li><strong>Toshiba, 500 GB.</strong> The USB test logged <em>Aborted by host</em> with 90% remaining. Reallocated, pending and uncorrectable sector counts were all zero. The logs didn’t explain the interruption. The next boot-drive check is a fresh test connected directly to the ThinkCentre’s SATA port.</li>
      <li><strong>WD My Passport, 1 TB.</strong> The USB backup candidate still had 40% remaining at the November 29 afternoon check, far past its roughly 3½-hour estimate. Its three sector counts were also zero, and it had yet to log a completed test. This WD has USB on the drive’s board and would stay external.</li>
    </ul>
    <p>A nightly copy would put the home files onto a second physical disk. A test restore after the first run would check that the important files can actually be recovered. Keeping the Expansion rescue copy through the reinstall gives the new setup time to prove itself.</p>
  </div>
</details>

This^ takes a long time, so I won't be finishing today.
The intention will be, once I have formatted it and installed the new OS on that, to get a proper daily sync going to an external drive, so I don't really care if it dies in the next year.  (that just means i get to start from a clean slate on a new linux distro!)

And that is where I leave you for now.

<style>
  .rescue-callout {
    margin: 1.4rem 0;
    border: 1px solid #bbb6e5;
    border-inline-start: .3rem solid #7464bc;
    border-radius: .65rem;
    background-color: #f3f0ff;
    color: #2a2342;
  }

  .rescue-callout > summary {
    padding: .8rem 1rem;
    cursor: pointer;
    font-weight: 700;
  }

  .rescue-callout > summary:focus-visible {
    outline: 2px solid currentColor;
    outline-offset: -.28rem;
    border-radius: .6rem;
  }

  .rescue-ai-label {
    display: inline-block;
    margin-inline: .3rem .55rem;
    color: #52418b;
    font-size: .82em;
    white-space: nowrap;
  }

  .rescue-callout-body {
    padding: .9rem 1rem 1rem;
    border-top: 1px solid #bbb6e5;
  }

  .rescue-callout-body > :last-child {
    margin-bottom: 0;
  }

  .rescue-callout-body a {
    color: #45318c;
    text-decoration: underline;
  }

  .rescue-callout-body code {
    color: #2a2342;
    background-color: #eae4fa;
  }

  .rescue-callout-body pre {
    background-color: #eae4fa;
  }

  .rescue-photo {
    margin: 1.4rem 0;
  }

  .rescue-photo img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: .4rem;
  }

  .rescue-photo figcaption {
    margin-top: .4rem;
    font-size: .9em;
  }

  .post-content .correction {
    padding: .06em .25em;
    border-radius: .2em;
    color: #493383;
    background-color: #f0eaff;
    box-decoration-break: clone;
    -webkit-box-decoration-break: clone;
  }

  .post-content .correction code {
    color: inherit;
    background: transparent;
  }

  @media (prefers-color-scheme: dark) {
    .rescue-callout {
      border-color: #7a6da9;
      background-color: #292338;
      color: #f5efff;
    }

    .rescue-callout-body {
      border-color: #7a6da9;
    }

    .rescue-ai-label,
    .rescue-callout-body a {
      color: #e0cfff;
    }

    .rescue-callout-body code,
    .rescue-callout-body pre,
    .post-content .correction {
      color: #f5efff;
      background-color: #413458;
    }
  }
</style>
