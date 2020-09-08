All function calls are made in a python shell which has executed the builder.py script.

**Step 1:** commit(DEVELOPMENT)

**Step 2:** push_all()

**Step 3:** Open _inliner folder_ at ".\_scripts\inliner\dist".

**Step 4:** Drag war3map.j from ".\release\map" to the inliner executable.

**Step 5:** Drag the newly created war3map-opt.j from ".\release\map" to test.bat in _inliner folder_. If parse is successful, proceed.

**Step 6:** Delete war3map.j and rename war3map-opt.j to war3map.j.

**Step 7:** build('release')

**Step 8:** optimize(RELEASE)

**Step 9:** Use an MPQ tool to extract war3map.j from ".\release_slk" into ".\release\map", replacing the old one.

**Step 10:** build('release')