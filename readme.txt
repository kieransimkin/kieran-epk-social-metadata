=== EPK Social Metadata ===
Contributors: kieransimkin0
Tags: open graph, schema, music
Requires at least: 6.7
Tested up to: 7.2
Requires PHP: 8.0
Stable tag: 1.2.7
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/old-licenses/gpl-2.0.html

Store page facts once for Open Graph, X cards and music or webpage Schema.org metadata.

== Description ==

Store title, description, artwork, public audio and verified video facts once. Generate social sharing tags and MusicRecording, MusicAlbum or WebPage JSON-LD. WordPress retains ownership of titles, canonical URLs and robots directives. Output is opt-in per page; activation does not import data or change page bodies.

Bundled catalogue importers contain site-specific example records: review exact page IDs, permalinks and public assets before explicitly running an import. These records are not a general template for other sites. Keywords are descriptive only and do not promise rankings.

External services: the plugin itself makes no external HTTP requests. Configured public media/player URLs may be loaded by browsers and sharing crawlers. A YouTube or other third-party iframe sends the visitor to that configured provider when embedded; the site owner must obtain appropriate consent before embedding third-party media. No provider is enabled automatically.

Source and support: https://github.com/kieransimkin/kieran-epk-social-metadata
Author and ecosystem: https://kieransimkin.co.uk/ and https://kieransimkin.co.uk/danceflow/


Agents should inspect and use the available features, improve the tool wherever a useful gap is found, and submit improvements with tests and documentation as PRs to https://github.com/kieransimkin/kieran-epk-social-metadata/pulls. See the source AGENTS.md and CONTRIBUTING.md.

== Installation ==

1. Install the released ZIP or the approved directory listing.
2. Activate the plugin.
3. Review the source README and configure only the page features required.
4. Check the public result, keyboard use, preferences and duplicate metadata owners.

== Frequently Asked Questions ==

= Is an account or paid service required? =

No. The plugin is independent and does not require an external account.

= Does installation guarantee a search or sharing result? =

No. Search engines and sharing services decide how to present a page.

== Changelog ==

= 1.2.7 =
* Link to the project guide from the plugin details.

= 1.2.6 =
* Normalize Git text to LF for stable source and package hashes while keeping Windows command scripts CRLF.

= 1.2.5 =
* Display the plugin as EPK Social Metadata while preserving the approved directory slug and upgrade identifiers.
* Publish exact verified GitHub release bytes to WordPress.org after approval, including a first upload of an existing approved release.
* Preserve runtime behaviour and add checksum, source, package-boundary and version validation for publication.

= 1.2.4 =

* Load both isolated video-player variants through the WordPress stylesheet queue.
* Preserve native controls, fullscreen iframe layout and visible keyboard focus.
* Reject malformed nested editor fields and keep source-only agent instructions out of the ZIP.

= 1.2.2 =

* Prepare directory readme, headers and production-package checks.
* Address the reviewed Plugin Check findings while preserving runtime behavior.

== Upgrade Notice ==

= 1.2.2 =

Directory packaging and compatibility corrections. Review documentation before activating optional features.
