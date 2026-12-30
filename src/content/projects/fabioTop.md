---
title: Fabio Spinning Top
subtitle: Door gift prototype inspired by SUTD mascot, Fabio
start: Sep 2026
end: Dec 2026
tags: [manufacturing, data analysis]
category: Academic
description: Leveraged design for manufacturing and statistical analysis for optimization of theoretical 100 piece product manufacturing
thumbNail: 'public\img\fabio\real_tpu.jpg'
---
<div class="highlight">
    <p><strong>Design brief:</strong> Design a SUTD open house gift that costs less than 10SGD per unit assuming total order of 100 units and uses at least 3 different manufacturing processes</p>
</div>

## Product Design
Our proposed design was a spinning with a articulated octopus figure resembling SUTD's mascot, turning the physics of circular motion into acute toy.

The spinning top had 4 main parts:

1. The base - injection moulded because of its relatively simple shape for faster cycle time
2. Hexagonal disk - steel component to increase moment of inertia
3. Tentacles - 3D printed print-in-place TPU articulated tentacles with weights at the end of each tip for added moment of inertia
4. 3-faced head - head can spin independently from the body allowing the user to hold it when launching the top

<div class="multi-image">
    <img
        src="/portfolio/img/fabio/fabio assembly.jpg"
    />
</div>

## Production

### 3D Printing
The head, tentacles and hexagonal peg were 3D printed. The head and tentacles were printed in TPU for higher durability and a tighter press fit in the bearing.

### Water Jet
The steel piece was cut using water jet. The piece was shaped as a hexagon to utilise the sheet metal material more efficiently. The disk was mounted onto the hexagonal peg to prevent the disk from spinning independently from the tentacles and the base.

### Injection Moulding
The mould for the base was originally 3D printed in PET-CF. However, the layer lines from the print led a rough surface finish. We switch to SLA printing, using Formlabs 100k Rigid resin to to withstand the high temperatures.

A table top injection moulding machine was used with PP pellets. Once the bases were moulded, a heat insert was placed in the center hole to help with mounting.

<div class="multi-image">
    <figure>
        <img
            src="/portfolio/img/fabio/tentacles.png"
        />
        <figcaption>
            Engineering drawing for tentacles
        </figcaption>
    </figure>
    <figure>
        <img
            src="/portfolio/img/fabio/water%20jet.jpg"
        />
        <figcaption>
            Water jet cut metal hexagons
        </figcaption>
    </figure>
    <figure>
        <img
            src="/portfolio/img/fabio/mould.png"
        />
        <figcaption>
            CAD of SLA mould design
        </figcaption>
    </figure>
</div>

### Assembly
1. Head press fit into the high-speed bearing
2. Metal hexagon mounted onto hex peg, then peg mounted to tentacles
3. base, peg, metal hexagon and tentacles clamped together with a screw
4. Bearing press fit into the tentacles
5. string wrapped around the neck groove in the tentacles.

Overall assembly cycle time was 1min.

<div class="multi-image">
    <img
        src="/portfolio/img/fabio/process%20time.png"
    />
</div>

## Statistical Analysis
I led the injection moulding and spin time testing.

For the injection moulding, the main concern was ensuring all tops were of similar mass to avoid voids and ensure similar spinning times. To reduce variations in the mass of the base, we experimented with comparing a control group (S1) to drying the pellets before moulding (S2) and increasing holding time (S3). However, ANOVA analysis concluded no significant change. Only 1/32 was rejected due to being underweight. Bases were also evaluated based on aesthetics. In total, 2/31 bases failed the aesthetics checks. The suspected cause of the defects was low packing pressure due to the quality of the injection moulding machine.

<div class="multi-image">
    <img
        src="/portfolio/img/fabio/IM%20failure.png"
    />
    <figure>
        <img
            src="/portfolio/img/fabio/IM%20control.png"
        />
        <figcaption>
            Process control charts
        </figcaption>
    </figure>
</div>

To optimize spin time, we tested 4 batches:
1. TPU head and tentacles 
2. TPU head and TPU weighted tentacles
3. Head and tentacles printed in PLA
4. Adjusted heat insert (reduce wobbling) with TPU head and tentacles

The 2nd batch showed the longest average spinning time. 

<div class="multi-image">
    <figure>
        <img
            src="/portfolio/img/fabio/spin.png"
        />
        <figcaption>
            Spin time data
        </figcaption>
    </figure>
    <figure>
        <img
            src="/portfolio/img/fabio/spin%20anova.png"
        />
        <figcaption>
            Spin time ANOVA analysis
        </figcaption>
    </figure>
</div>

## Conclusion
Our proposed design process passed our requirements. The tops had a 100% survival rate in the 1m drop tests, scored above average on the survey rating the aesthetics and cost less than 10SGD to produce. However, improvements can still be made, seen in the image below.

<div class="multi-image">
    <img
        src="/portfolio/img/fabio/conclusion.png"
    />
</div>