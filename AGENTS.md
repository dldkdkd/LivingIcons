# Adam’s public site and package repository

## Run locally

- This is the static `main` branch of `dldkdkd/LivingIcons`. No site build, package installation, bundler or JavaScript runtime is required. `.nojekyll` and the existing case-sensitive `/LivingIcons/` URLs matter.
- Preview `index.html` in a browser when permitted. For directory links like `depictions/dockpages/`, serve the checkout with a static HTTP server that supports `index.html`. For example, on a development machine with Python 3, run `python3 -m http.server 8000 --bind 127.0.0.1` at the root and visit `http://127.0.0.1:8000/`. Python is not required for the checks below. Do not deploy for testing.
- `index.html` is Adam’s storefront. `haraka/index.html` is the product page under `/LivingIcons/haraka/`. Both use `assets/portfolio.css`. The Mix icons are original inline SVGs; playback is opt-in. Keep legacy Gallery art and credits separate from promotional content. The two 1200×630 share cards are static PNGs, not screenshots. Check GitHub Issues is still enabled before changing the support links.
- **Pre-publication check:** inspect the full outgoing commit range for third-party promotional assets and private information, including Git author and committer addresses. Do not rewrite history without explicit authorization.

## Check changes offline

Run from the checkout root. `git diff --check` checks whitespace before commit. Check new files with `git status --short` too. This read-only Perl check verifies Gallery index paths, unique mapped IDs, counts and corresponding loose files. A manifest can start with a UTF-8 BOM.

```sh
LC_ALL=C perl -MJSON::PP -e '
  sub json {
    open my $fh, "<", shift or die $!;
    local $/; my $data = <$fh>; $data =~ s/^\xef\xbb\xbf//;
    return decode_json($data);
  }
  for my $t (@{json("gallery/index.json")->{themes}}) {
    for (qw(preview download)) { die $t->{name} unless -s "gallery/$t->{$_}" }
    (my $dir = "gallery/$t->{download}") =~ s{[^/]+$}{};
    my $m = json($dir."manifest.json");
    die $dir unless $m->{theme}{themeID} eq $t->{id};
    my (%ids, %files);
    for (@{$m->{files}}) {
      die $dir if $ids{$_->{bundleID}}++ || $files{$_->{file}}++;
      die $dir unless -s ($dir.$_->{file});
    }
    my @gifs = glob($dir."files/*.gif");
    die $dir unless @gifs == keys(%ids) && @gifs == $t->{iconCount};
    print "$t->{name}: $t->{iconCount}\n";
  }'
```

- When investigating a discrepancy, compare each mapped file with `<theme>/<bundleID>/icon.gif` inside the referenced ZIP, e.g. using Perl `IO::Uncompress::Unzip`. Do **not** count unmatched ZIP extras as app icons. The client catalog is `gallery/index.json`; per-theme `gallery-entry.json` files are historical, not replacements for it.
- Check fragments and case-sensitive targets for HTML, README, CSS and SVG. Resolve `https://dldkdkd.github.io/LivingIcons/` against the checkout, and CSS URLs relative to `assets/`. Keep the canonical URL, Sileo source and manual source URL consistent. Check software names, versions, depiction paths, sizes and SHA-256 against `Packages`; verify `Release` against the three `Packages*` indexes. `update_repo.py` rewrites package metadata and is **not** a site build or a test.
- When browser testing is authorized: check 320, 390, 768 and 1280 CSS pixels, zoom and large text, Arabic direction, link focus and skip navigation. With keyboard and a screen reader, change priority on the product page: Music follows the first theme, Weather stays Grove and Photos stays Dusk. Toggle animations on and off, and expand the FAQ on both pages. Check reduced motion with playback off. Check README rendering on GitHub separately from the site.

## Public boundary

Haraka (حركة) is an upcoming paid release, not an available package. Keep the private tweak, source and paid builds out of this repository. Do not advertise a store, approval, price, date or compatibility without confirmation. The original LivingIcons package has been retired from this source. Keep LivingIcons Dumper separate. Preserve `/LivingIcons/`, the Gallery including historical names, and the remaining package, depiction and archive URLs. This source tracks `Packages`, `Packages.gz`, `Packages.bz2` and `Release` directly. When changing the package set, run `python3 update_repo.py` on a machine with Python 3 and `dpkg-deb`, or filter the existing stanzas for a removal and regenerate both compressed feeds and all Release checksums. Verify decompressed bytes and each remaining package before publishing. A push can change the live site; leave work local unless explicitly asked to publish.
