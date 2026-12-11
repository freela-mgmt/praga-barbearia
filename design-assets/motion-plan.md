# Motion plan — Porem engineering + Emil

Authority: blueprint motion-spec owns observed effects. Emil review focuses on execution and documented gaps; no aesthetic replacement. Skills read: emil-design-eng, ask-emil, animate, choreograph, gestures, find-animation-opportunities and review-animations.

| Moment | Purpose/frequency | Implementation | Reduced motion |
|---|---|---|---|
| Header at80px scroll | Spatial continuity, occasional | Measured full bar→pill, max-width2s, physical curve from bundle; CSS retargets on reverse | Immediate state |
| Proof rails | Continuous reference narrative, first visit | Native CSS translateX loops78s/84s, opposite directions; hover/touch and explicit pause | Static manual scrolling |
| Section heading entry | Reference reveal, once | IntersectionObserver,700ms translateY30px/scale.96→1, cubic(.22,1,.36,1) | Content stays visible |
| Service/portrait hover | Discoverability, occasional |500ms image scale1.05, fine-pointer only | No movement |
| Mobile services/team | Explore options, occasional | Native horizontal overflow + snap, no per-pointer React state, keyboard links | Native scroll without animated snapping requirement |
| Menu | State indication, occasional |500ms overlay fade, Escape/close/focus return and focus containment | Immediate content |
| FAQ | State indication | Native button region, instantaneous text disclosure,200ms icon | No transform |
| Video | Content evidence, opt-in | Actual MP4 with audio; native controls, user play, pause other video/hidden tab | No autoplay in either mode |

No3D: reference has no verified3D scene and task has no3D purpose. No GSAP dependency is needed for CSS/observer equivalents. Original page loads GSAP, but per-effect attribution remains unknown.

Documented differences: footer uses static factual columns; uniform per-item menu stagger is omitted for keyboard immediacy. These are accessibility-focused noncritical interaction adaptations; the overlay, nav morphology and core loops are preserved. No claim of exact temporal replication for these two noncritical groups.
