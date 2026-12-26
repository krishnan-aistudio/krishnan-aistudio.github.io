# krishnan-aistudio.github.io

The website for **FrameSort – Gallery Organizer**, served by GitHub Pages at
https://krishnan-aistudio.github.io

- `app-ads.txt`: tells ad companies who may sell FrameSort's ads. AdMob reads it at
  https://krishnan-aistudio.github.io/app-ads.txt, so keep it at the top level of this repository.
  The publisher number must match the AdMob account used in the app.
- `index.html` and `img/`: the FrameSort page.
- `privacy-policy.html`: the privacy policy that Google Play links to, so keep its address. It has the
  same text as `PRIVACY_POLICY.md` in the app's repository: change both together.
- `models/`: the picture model the app downloads for Smart sorting. The app checks its exact size and
  SHA-256, so never replace, rename or delete a file here; add a new model under a new name.

Keep this repository public: the app, Google Play and AdMob all read from it.
