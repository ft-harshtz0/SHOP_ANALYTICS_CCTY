# SHOP_ANALYTICS_CCTY

--
Five lines on what still does not work and why:

1.The recovery of 2 person's mixed at same spot at same time when blocked isn't perfect as the code can mix up them as it only checking position not person		

2.the line crossing count can still go wrong if a person just stands near the doorway and moves back n forth slowly, as the debounce only catches fast jitters not slow ones

3.dwell and crowd timing can mess up during occlusion, as the tracked position can shift a bit when a person is partly blocked, making it look like they left the zone for a sec when they didnt

4.the line and zone coords were set using just one frame from the video, so they work for that view but dont adjust if lighting or angle changes later in the clip

5.whenever a person's id accidentally splits into two during tracking, they end up counted twice, both in the in/out numbers and in the heatmap, this is probably the biggest source of error overall
--
