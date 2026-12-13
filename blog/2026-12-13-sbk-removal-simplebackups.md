---
slug: sbk-removal-simplebackups
title: SBK Removal in SimpleBackups
authors: melanx
tags: [news]
---

I thought a bit about SimpleBackups while working on it/letting Claude work on it. I'm not happy with that. Here's what
will change.

<!-- truncate -->

First of all, I'm not happy with the influence of AI in such a way for SimpleBackups. SimpleBackups is a mod which 
should create backups. Backups need to be reliable. I thought creating a new compression format would be cool. 
Optimizing the way how everything is stored. Compressing chunk data even more, sorting chunks differently to have a
better compression. Using existing compression methods to make it work. I was happy, my own file format - faster, 
smaller. 

I didn't think about the downsides. The biggest problem: I don't fully understand the file format. It wasn't such a big
problem if it wasn't the format "I" am working on. For example, I don't understand how ZIP compression works as well, 
but that's a problem I don't have to work on. I'm using it, others improving it. I'm only letting AI find problems, let
it fix the problems. If it makes a mistake, I don't know how to find out about it. For a backup mod, this is such a big
no-go.

That's why I will remove SBK in the first release of 27.1 from SimpleBackups. I will still try to improve the sbk cli
and gui tool. Obviously, using AI. Those two projects aren't critical. They don't need to be as reliable as a backup
mod.

Sorry if anybody started liking SBK. I'd be happy if nobody ever used it :)

Thanks for reading &lt;3
