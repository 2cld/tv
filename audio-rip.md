# Windows
To rip a CD using Windows Media Player Legacy on Windows 11, open the classic app, set your format to FLAC in the Rip settings, and click Rip CD.
(Note: Make sure you open the "Legacy" version, as the newer Windows 11 "Media Player" app also supports ripping, though the Legacy version offers more granular file-naming controls).

Step 1: Open Windows Media Player Legacy

1. Click the Start button or press the Windows key on your keyboard.
2. Type Windows Media Player Legacy and click the app to open it.
3. If this is your first time opening it, choose Recommended settings and click Finish.

Step 2: Configure Your Format & Folder Settings

Before inserting your first disc, set up your file format and destination so everything stays organized:
1. In the top toolbar, click Organize > Options (if you don't see the top menu bar, press Ctrl + M).
2. Click the Rip Music tab.
3. Choose where files are saved: Under Rip music to this location, click Change... to pick your destination folder (such as a network share or dedicated media drive).
4. Set the file naming structure: Click File Name... and check the boxes you want (e.g., Track Number, Song Title). Leave the separator as a hyphen or space, then click OK.
5. Select your audio format: Under Rip settings, click the Format dropdown and select FLAC (Lossless).
6. Optional automation: Check Rip CD automatically and Eject CD after ripping if you are ripping a large stack of discs and want a faster assembly-line workflow.
7. Click Apply, then OK.

Step 3: Insert and Rip Your CD

1. Insert an audio CD into your optical drive.
2. The album should appear in the left-hand navigation pane. Click on the album title to view the tracklist.
3. Verify that Windows Media Player automatically pulled the correct Artist, Album, and Track Titles.
	• If it says "Unknown Album": Right-click the album art placeholder and select Find album info to search the online database manually.
4. Uncheck any tracks you do not want to rip (all tracks are checked by default).
5. Click Rip CD in the top toolbar.
6. Wait for the Rip Status column to show Ripped to library for every track before removing the disc.

Quick Tip on Plex & Metadata

Windows Media Player Legacy occasionally pulls low-resolution cover art or inconsistent "Album Artist" tags for compilation CDs. If you plan to drop these folders straight into Plex, double-check that the Album Artist field is populated on multi-artist albums so Plex doesn't split a single soundtrack into 15 separate albums.
If you run into any missing track info on older/obscure CDs or want a quick way to batch-fix metadata and high-res cover art afterward, let me know and I can recommend a lightweight tagging tool.

## Windows online album db

- Use [https://picard.musicbrainz.org/](https://picard.musicbrainz.org/)

For looking up or fixing missing CD metadata, I would use MusicBrainz (ideally paired with its free desktop tagger, MusicBrainz Picard).
Because Windows Media Player Legacy relies on older, less frequently updated databases (like freedb/AllMusic), it often misses obscure, independent, or newer releases. MusicBrainz is the gold-standard, community-maintained open music encyclopedia—and it is also the exact database Plex uses behind the scenes to match your music library.

Top Online Album Databases

| Database	| Best For	| Why It Stands Out |
|---|---|---
| MusicBrainz (musicbrainz.org)	| Overall accuracy & Plex compatibility	| Uses acoustic fingerprinting (AcoustID) and disc Table of Contents (TOC) IDs to identify the exact pressing, region, and release year of a CD.| 
| Discogs (discogs.com)	| Rare, indie, & physical pressings	| Massive user-submitted database of physical releases, making it unbeatable for obscure local bands, promo CDs, and specific matrix numbers.| 
| GnuDB (gnudb.org)	| Legacy CDDB rippers	| The active, open-source successor to the now-defunct freedb service; useful if you need a drop-in URL for older CD ripping software.| 


How to Easily Apply This Info to Your Ripped Files

Instead of manually typing track names into Windows Media Player, rip your CD as-is (even if it says Unknown Album) and run the folder through one of these free tools:
- • MusicBrainz Picard (Best Automated Workflow):
	1. Drag your ripped album folder into Picard and click Cluster > Lookup (or Scan if track names are completely blank, which analyzes the actual audio waveform).
	2. Picard pulls the exact metadata and high-resolution cover art from MusicBrainz and embeds it directly into your FLAC files.
	3. Click Save and drop the folder straight into Plex.
- • Mp3tag (Best for Manual Control & Discogs):
	• If MusicBrainz doesn't have an obscure CD, open the folder in Mp3tag, click Tag Sources > Discogs, search by album name or barcode, and apply the tags in one click.
(Note: Both Picard and Mp3tag are free and run on Windows and Linux).

If you'd like, let me know:
- • Whether you want to fix metadata on CDs you've already ripped or point your ripper directly to MusicBrainz/GnuDB before ripping
- • If you're running into trouble matching compilation albums or multi-disc box sets
I can walk you through the exact tagging setup so Plex organizes them cleanly.


# Linux

To rip CDs to FLAC from the Linux command line, I would use abcde (A Better CD Encoder).
It automates the entire workflow—fetching metadata from MusicBrainz, reading the disc securely with cdparanoia, encoding to FLAC, tagging the files, and sorting them into clean folders—all with a single command.

1. Install abcde and Dependencies

On Debian/Ubuntu-based systems, install abcde along with the FLAC encoder, cdparanoia (for error-checked reading), and MusicBrainz Perl libraries for metadata lookups:
```bash
sudo apt update
sudo apt install abcde flac cdparanoia libmusicbrainz-discid-perl libwebservice-musicbrainz-perl glyrc
```
Use code with caution.
(Note: glyrc is optional, but it allows abcde to automatically download album cover art).

2. Create Your Configuration File (~/.abcde.conf)

Create a config file in your home directory so you don't have to pass flags every time you insert a disc:
```bash
nano ~/.abcde.conf
```
Use code with caution.
Paste the following configuration, adjusting OUTPUTDIR to match your storage path (such as a mounted NAS share or Plex media folder):

```ini
# Output format and encoder
OUTPUTTYPE="flac"
FLACOPTS="-s -e -V -8"

# Secure ripping via cdparanoia
CDROMREADERSYNTAX=cdparanoia
CDPARANOIA=cdparanoia
CDPARANOIAOPTS="--never-skip=40"

# Metadata & Cover Art
CDDBMETHOD=musicbrainz
GLYRC=glyrc
ALBUMARTFILE="cover.jpg"
ALBUMARTTYPE="JPEG"

# Destination and Plex-friendly folder structure
OUTPUTDIR="$HOME/Music"
OUTPUTFORMAT='${ARTISTFILE}/${ALBUMFILE}/${TRACKNUM} - ${TRACKFILE}'
VAOUTPUTFORMAT='Various/${ALBUMFILE}/${TRACKNUM} - ${ARTISTFILE} - ${TRACKFILE}'

# Clean up filenames (replaces spaces with underscores if desired, or keep spaces)
mungefilename ()
{
  echo "$@" | sed -e 's/^\.*//' | tr -d ":><|*/\"'?[:cntrl:]"
}

# Automation: Eject when done and skip manual prompt if single match found
EJECTCD=y
INTERACTIVE=n
```
Use code with caution.
Save and exit (Ctrl + O, Enter, Ctrl + X).

3. Rip a CD

Insert your audio CD and simply run:
```bash
abcde
```
Use code with caution.
What happens next:
1. abcde scans the disc and queries MusicBrainz for the tracklist and cover art.
2. cdparanoia reads each track, automatically re-reading sectors if it hits scratches or jitter.
3. flac encodes the tracks at compression level 8 (maximum lossless compression), embeds the tags, saves cover.jpg into the album folder, and ejects the disc when finished.

Alternative: whipper (Strict EAC Equivalent)

If you want AccurateRip checksum verification (matching the exact bit-perfect standard of Exact Audio Copy on Windows), use whipper:
 - • Install: sudo apt install whipper
 - • Usage: Run whipper cd rip (requires a one-time drive offset calibration with whipper drive analyze and whipper offset find). It is slightly slower than abcde to set up, but it generates a full verification log proving your rip is 100% error-free.
If you'd like, let me know:
 - • Your Linux distribution (if not Ubuntu/Debian)
 - • Whether you want AccurateRip verification via whipper or a headless auto-rip script triggered whenever you close the CD tray
I can give you the exact setup commands or udev rule to automate it.



