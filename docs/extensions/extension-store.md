---
title: Extensions Store
sidebar_position: 17
---

# Extensions Store

The **Extensions Store** is Turbo-IDE's catalog of community extensions. Every extension in it is reviewed by the Turbo-IDE team before it appears, so the blocks you load from the Store are checked and safe to run. It is the place to discover new blocks made by other people and to publish an extension of your own.

## Opening the Store

Open the editor's **Tools** menu and choose **Extensions Store**, or pick **Visit Extension Store** at the bottom of the [extension library](/extensions/overview). The Store opens in its own window so you can browse without leaving your project.

## Browsing and using an extension

- Search or filter the catalog, then click an extension to load it. Its blocks are added to the palette immediately and are saved with the project, so anyone who opens the project later gets the same blocks.
- Each entry shows the extension's name, author, version, and description, with a cover image when the author provided one.
- Loading a Store extension is the same as loading any other extension: the blocks appear as a new category at the bottom of the blocks palette. See [Extensions Overview](/extensions/overview) for how built-in and remote extensions differ.

## Publishing an extension

Choose **Publish an extension** in the Store to submit your own. You provide:

- The extension's **ID** and **name**.
- A **public author name** shown on the listing.
- A **version** and **description**.
- An optional **cover image** (PNG, JPEG, or WebP, up to 2 MB).

Submissions do not require or send an account session token. The Worker applies an IP-based submission limit and holds every submission for admin review, so a new extension does not appear in the Store until it is approved.

## Review and updates

Administrators review the submitted JavaScript in the main-page admin panel. Approval publishes the version to the Store automatically. Administrators can update the metadata, cover, or code of an approved version, or remove all versions of an extension from the Store. Pending submissions and updates are not listed.

## If you just want to use an extension yourself

If you want to load an extension without publishing it, choose **Custom Extension** in the extension library instead. See [Custom Extensions](/extensions/custom-extension) for loading from a URL, a local file, or pasted JavaScript, including the difference between sandboxed and unsandboxed extensions.

## See also

- [Extensions Overview](/extensions/overview)
- [Custom Extensions](/extensions/custom-extension)
- [Building Extensions: Introduction](/building-extensions/introduction)