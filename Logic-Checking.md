As Locomotion and OpenLoco are deterministic simulations you can check that a PR has had no logic regressions using the simulate command and compare results from `master` and the `feature_branch`.

You will need an appropriately busy save file to compare to maximise that all the logic you are modifying is used. Ask Aaron or Duncans_pumpkin on discord for one if you do not have one.

Make sure you have default config settings when comparing. Autosave frequency can effect results so keep it at default (1 month).

1. Checkout `master` and build.
2. Run a 1000 tick simulation on the build with the following command `simulate <Path to busy save file> 1000 -o <Path to simulate result output>`. Suggest calling the resultant output `1000Tick_master.sv5`.
3. Uncompress the resultant file to make comparisons easier with the following command `uncompress <Path to simulate result output>`.
4. Checkout `feature_branch` and build.
5. Repeat steps 2 and 3 but call your resultant file something different such as `1000Tick_feature.sv5`.
6. Perform a binary comparison between the two files. VBinDiff is a simple comparison program for this although not the most GUI friendly. The two files should be identical but there may be some minor differences as we don't know every variable that is saved and if it is deterministic. It's a good idea to produce a couple of resultant files and compare between them to confirm they are deterministic.