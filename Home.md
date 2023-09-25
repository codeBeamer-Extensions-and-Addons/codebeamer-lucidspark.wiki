<div align="center">
<img src="https://github.com/codeBeamer-Extensions-and-Addons/codebeamer-lucidspark/assets/70019423/7273fdfe-2a91-42a1-8c21-ab9db18ef418"/>
</div>

<p align="center">
  <a href="https://github.com/codeBeamer-Extensions-and-Addons/codebeamer-lucid/#Accessibility-/-Installation">Installation</a> |
  <a href="https://github.com/codeBeamer-Extensions-and-Addons/codebeamer-lucid/CHANGELOG.md">Changelog</a>
</p>

<h3 align="center">Visualize your codeBeamer issues in Lucidspark!</h3>

<p align="center">
    This is a Plugin for <a href="https://lucidspark.com">Lucid</a> that allows you to visualize Issues managed on a <a href="https://codebeamer.com">codeBeamer</a> instance, <br/> visualizing them as App Cards on your documents.
</p>

---

## About

_codebeamer-cards for Lucidspark_ aims to bring you the same experience as we did with [_codebeamer-cards for miro_](https://github.com/codeBeamer-Extensions-and-Addons/codebeamer-miro), enabling dynamic, interactive planning & backlog visualization with Issues managed in codebeamer.  

The extension couples the custom import modal known from _codebeamer-cards for miro_ with the [Lucid Extension API](https://developer.lucid.co/extension-api), retaining familiarity for miro-users and profiting from the powerful API that Lucid offers.  

Development is actively ongoing, an MVP is planned to ship at the beginning of October 2023, and iterations that bring the extension on par or even beyond what the miro integration did are planned already.

## Accessibility / Installation

The extension is _not_ available on the Lucid marketplace, and our first priority is internal use. We whatsoever don't rule out an eventual public release.  
You can still use the extension for yourself or your organization, by creating your own Lucid Developer Application. You can read more on it on the [Lucid Developer Docs](https://developer.lucid.co/extension-api/#getting-started).

## Features

### Planned

We _aim_ to bring at least the [features that _codebeamer-cards for miro_](https://github.com/codeBeamer-Extensions-and-Addons/codebeamer-miro#features) used to provide, specifically:

- Import codebeamer items, visualizing them as data-rich card shapes
- Support self hosted codebeamer instances
- Powerful item filter, supporting CBQL statements
- Editing planning-relevant item attributes on-board
- Visualize relations between items

### Released

With our first MVP however, only following features will ship:

**Powerful item filter, supportin CBQL statements**

Filter by selecting fields & values, optionally specifying AND/OR logic, or flatout use a CBQL statement.

![cb_lucid_filter](https://github.com/codeBeamer-Extensions-and-Addons/codebeamer-lucidspark/assets/70019423/bb6815ec-359d-4540-8a7a-80b06ccec18a)

**Import items as cards**

Though currently far from the splendor of our miro cards, a first minimal import of items as cards on a document can be done.
The cards currently only show name, description in wiki-syntax (subject for removal), as well as assignee and estimate and can not be synched or updated.

![cb_lucid_import_mvp](https://github.com/codeBeamer-Extensions-and-Addons/codebeamer-lucidspark/assets/70019423/2dfe6256-ec81-4af9-a46c-86212ad59c12)

## Contribute

Feel free to fork the repository, and extend it to your heart's delight. We're coding in Typescript with [React](https://react.dev/) & the [Lucid Extension API](https://developer.lucid.co/extension-api/#getting-started).
