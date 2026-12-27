<script>
    import Info from '../../components/Info.svelte';

    let research = $state(true);
    let work = $state(false);
    let education = $state(false);
    
    let researchColor = $state("--green");
    let workColor = $state("--blue");
    let eduColor = $state("--blue")

    let toggleResearch = () => {
        research = true;
        researchColor = "--green";
        work = false;
        workColor = "--blue";
        education = false;
        eduColor = "--blue";
    }
    let toggleWork = () => {
        research = false;
        researchColor = "--blue";
        work = true;
        workColor = "--green";
        education = false;
        eduColor = "--blue";
    }
    let toggleEducation = () => {
        research = false;
        researchColor = "--blue";
        work = false;
        workColor = "--blue";
        education = true;
        eduColor = "--green";
    }
</script>
<h1>hey, I'm Ace.</h1>

<p>I'm a second-year undergraduate student at MIT, studying [ <a href="https://www.eecs.mit.edu/">computer science</a> | <a href="https://cmsw.mit.edu">comparative media studies (CMS)</a> ]. </p>
<p>I like <a href="https://letterboxd.com/cemeteryscene/">movies</a>, <a href="https://cemeterysummoning.github.io/sketches/">creative coding</a>, and reading wikipedia. I take <a href="/media">photos</a> sometimes.</p> I am primarily interested in research questions about [ <span style="color: var(--mauve);">computability and complexity theory</span> | <span style="color: var(--mauve);">sociotechnical systems</span> | <span style="color: var(--mauve);">education</span> ], but I'm always eager to learn more about anything!

<h2 id="categories">[ <a class="category" onclick={toggleResearch} role="button" tabindex=0 style="color: var({researchColor});">research</a> | <a class="category" onclick={toggleWork} role="button" tabindex=0 style="color: var({workColor});">work</a> | <a class="category" onclick={toggleEducation} role="button" tabindex=0 style="color: var({eduColor});">education</a> ]</h2>

{#if research}
    <table class="md:table-fixed table-auto w-[98%]"><tbody>
    {#snippet entry(year, txt, name, link, ls)}
        <tr><td class="year w-1/5 border-y-2 align-top">{year}</td>
            <td>{txt} <a href={link}>{name}</a> <br> <Info info={ls} /></td>
        </tr>
    {/snippet}
    {@render entry("05/2026 —", "research assistant with the", "Programming Languages and Verification Group", "http://plv.csail.mit.edu/", [
        'Undergraduate researcher with Dr. Adam Chlipala\'s PLV group, working with Joonhyup Lee and Elvis Liu on formal verification for FPGA hardware.',
        'Developing and implementing safety protocols for AI compute within data center facilities.',
        'Implemented cryptographic hashing algorithms and message authentication codes in Bluespec SystemVerilog (BSV), proved correctness and performance theorems with the Rocq Theorem Prover.',
        'Coauthor on a pending submission to PLDI for my work on proving functional and timing correctness with modular deployments of a SHA256 cryptographic primitive.'
    ])}
    {@render entry("02/2026 — 08/2026", "research assistant with the", "MIT Visualization Group", "https://vis.csail.mit.edu", [
        'Worked as an undergraduate researcher with Dr. Arvind Satyanarayan on multiple projects relating to visualization and human-computer interaction.',
        'Worked with Dr. Josh Pollock for GoFish, a library for a formal and declarative visualization grammar; designed UIs for robust API documentation and implemented area partition features for TreeMap visualizations',
        'Working with Arnav Verma on modeling natural language responses to visualizations; designing a domain-specific language equipped with a set of cognitive operators and a type system to express the inferences viewers make when viewing a visualization',
        'Reasoning about cognitive affordances of different visual operators present within a graph that enable or repress different understandings and interpretations compared to others'
    ])}
    {@render entry("10/2024 — 01/2026", "research assistant with", "MIT FutureTech", "https://futuretech.mit.edu/", [
        'Worked with Dr. Jayson Lynch as part of the Measuring Progress in Algorithms project.',
        'Surveyed and analyzed time and space complexity of quantum algorithms to document the progress being made in the frontiers of quantum algorithm development.',
        'Contributed complexity data to the Quantum Economic Advantage Calculator.'
    ])}
    {@render entry("01/2026", "digital humanities researcher with", "MIT Concourse", "https://concourse.mit.edu", [
        "Worked with Dr. Daniel Keliher and Dr. Erica Zimmer, examining the EEBO-TCP/VEP Early Modern Science collection",
        "Developed clustering and temporal trend models, conducting topological data analysis using methods inspired by Mapper and persistent homology",
        "Exploring textual influences and developments in early scientific writing, with the goal of extending claims to early modern corpora"
    ])}
    {@render entry("09/2025 — 12/2025", "research assistant with", "MIT IDSS", "https://idss.mit.edu", [
        "Worked with Dr. Crystal Lee and Prof. Catherine D'ignazio on performing qualitative coding on cross-disciplinary scholarship on the conception of a carceral technology",
        'This involved conducting qualitative research into instances of fieldwork relating to carceral technologies across anthropology, sociology, law, and other social science-based fields.'
    ])}
    {@render entry("06/2025 — 08/2025", "undergraduate research fellow at", "NIST", "https://www.nist.gov/surf", [
        'Work as part of the NIST Summer Undergraduate Research Fellowship',
        'Worked with Dr. Justyna Zwolak and Dr. Merritt Losert on optimizing latched readouts of quantum dot hybrid qubits',
        'Designed a U-Net-based image processing pipeline for line and point localization from charge stability diagrams (CSDs), which are integral to localizing readout locations for QDHQ-based devices.',
        'Presented a poster at the 2025 Quantum Computing Program Review (QCPR)',
        'Author on a pending submission to PRX Intelligence (arXiv:2609.05686).'
    ])}
    {@render entry("05/2023 — 03/2024", "research assistant with", "UMD CCRL", "https://ccrl.umd.edu/", [
        'Worked with Dr. Yancy Diaz-Mercado in the Collaborative Controls and Robotics Lab (CCRL)',
        'Created software for advancing remote robotic actuation projects', 
        "Programmed training data annotation program from HTML, CSS, and JavaScript for Google DeepMind's TAPIR point-wise tracking model",
        "Researched agent tracking and control theory for MagnetoSuture, an autonomous, minimally invasive, and tetherless surgical system",
        "Presented a poster at the IEEE Integrated STEM Education Conference 2024: Facilitating a Hands-On Approach to Open and Modular Engineering Projects through Software Design and Data Collection (doi: 10.1109/ISEC61299.2024.10665240)"
    ])}
</tbody></table>
{/if}
<!-- add bulleted list for more details under each -->

{#if work}
<table class="md:table-fixed table-auto w-[98%]"><tbody>
    {#snippet entry(year, txt, name, link, ls)}
        <tr><td class="year w-1/5 border-y-2 align-top">{year}</td>
            <td>{txt} <a href={link}>{name}</a> <br> <Info info={ls} /></td>
        </tr>
    {/snippet}
    <!-- {@render entry("06/2027 —", "software engineering intern at", "Google", "https://about.google/company-info/", [
        "interning with the Spanner Graph team at Google Cloud",
        "working on agentic workflows for knowledge graph construction from set ontologies"
    ])} -->
    {@render entry("02/2026 —", "undergraduate teaching assistant for", "6.1210: Introduction to Algorithms", "https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/", [
        "MIT EECS teaching staff for the introductory algorithms course",
        "Taught fundamental topics in algorithm design and analysis, such as dynamic programming, data structure analysis, and graph problem reductions"
    ])}
    {@render entry("10/2026 — 12/2026", "grader for", "18.404: Introduction to the Theory of Computation", "https://math.mit.edu/~sipser/18404/", [
        "MIT Math/EECS grading staff under Dr. Michael Sipser"
    ])}
    {@render entry("02/2026 — 05/2026", "undergraduate teaching assistant for", "CC.1802: Multivariable Calculus", "https://concourse.mit.edu/class/cc-1802/", [
        "MIT Concourse teaching staff for multivariable calculus, under Daniel Keliher"
    ])}
    {@render entry("07/2026", "counselor for", "√mathroots @ MIT", "https://mathroots.mit.edu/", [
        "Residential counselor duties for √mathroots @ MIT, a high school program with MIT PRIMES"
    ])}
    {@render entry("09/2025 — 12/2025", "tutor with", "MIT HKN", "https://hkn.mit.edu", [
        "tutored students taking 6.1210: Introduction to Algorithms"
    ])}
    {@render entry("10/2025 — 04/2026", "undergraduate scholar with", "MIT SERC", "https://computing.mit.edu/cross-cutting/social-and-ethical-responsibilities-of-computing/SERC-scholars-program/", [
        "Member of the Social and Ethical Responsibilities of Computing Scholars program",
        "Participated in weekly discussions and projects pertaining to human-chatbot interactions and their ethical implications",
        "Designed a prototype for a supplemental application for mindful tracking of AI chatbot usage"
    ])}
    {@render entry("09/2025 —", "mail room worker at", "East Campus", "https://ec.mit.edu/about", [
        "Managed incoming mail and packages for residents across East Campus, a dormitory at MIT"
    ])}
    {@render entry("07/2024", "course instructor for", "BWSI Quantum Software", "https://beaverworks.ll.mit.edu/CMS/bw/bwsi_quantum_software", [
        "Teaching staff for the Beaver Works Summer Institute, 2024, with Melvin Lin",
        'Taught supplementary material about quantum computing algorithms and theory to high school juniors and seniors',
        "Lectured on mechanics behind mathematical qubit representations and Grover's algorithm",
        'Provided assistance to students during final team projects, including an implementation of the Variational Quantum Classifier'
    ])}
    {@render entry("2021 — 2024", "regional director for", "Steel City Codes, D.C. chapter", "https://www.steelcitycodes.org/", [
        "Organized free programming education summer camps and classes for students from grades 4-8",
        "Led outreach efforts to students of historically underprivileged backgrounds, aiming to level the playing field of computer science opportunities",
        "Taught introductory to intermediate level Python, Java, and web design courses"
    ])}
</tbody></table>
{/if}

{#if education} 
<table class="md:table-fixed table-auto w-[98%]"><tbody>
    <tr><td class="year w-1/5 border-y-2">2024 -</td><td>Massachusetts Institute of Technology
        <ol class="pl-4 text-sm">
        <li>→ B.S. in Computer Science (6-3)</li>
        <li>→ IEEE Eta Kappa Nu honor society inductee</li>
        <li>→ Tau Beta Pi Engineering honor society member</li>
        <li>→ Laureates and Leaders scholar</li>
        </ol>
    </td></tr>
    <tr><td class="year">2020 - 2024</td><td>Montgomery Blair High school
        <ol class="pl-4 text-sm"><li>→ Science, Mathematics, and Computer Science Magnet Program</li></ol>
    </td></tr>
    <tr><td class="year">2022</td><td>MIT Beaver Works Summer Institute in Quantum Software
        <ol class="pl-4 text-sm">
        <li>→ Dr. Bob Berman Award for Excellence in Engineering</li>
        </ol>
    </td></tr>
</tbody></table>

<h2 id="coursework">coursework and credits</h2>
{#snippet course(year, ls)}
        <tr><td class="year w-1/5 border-y-2 align-top">{year}</td>
            <td><Info info={ls} /></td>
        </tr>
    {/snippet}
<table class="md:table-fixed table-auto w-[98%]"><tbody>
    {@render course("Fall 2026", [
        '6.S057  — Verified Software Engineering',
        '6.5430  — Quantum Complexity Theory',
        '18.435  — Quantum Computation',
        'STS.410 — Technology and Capital',
        'STS.083 — Computers and Social Change',
    ])}
    {@render course("Spring 2026", [
        '6.1903  — Introduction to Low-level Programming in C and Assembly',
        '6.1910  — Computation Structures',
        '6.1220  — Design and Analysis of Algorithms',
        '6.S058  — Introduction to Computer Vision',
        '4.602   — Modern Art and Mass Culture',
    ])}
    {@render course("Fall 2025", [
        '6.4400  — Computer Graphics',
        '18.4041 — Theory of Computation',
        '18.600  — Probability and Random Variables',
        'CMS.614 — Critical Internet Studies',
    ])}
    {@render course("Spring 2025", [
        '6.1210  — Introduction to Algorithms',
        '6.3900  — Introduction to Machine Learning',
        'CC.8022 — Electricity and Magnetism',
        '7.016   — Introductory Biology',
        'STS.012 — Technologies and Controversies in Everyday Life'
    ])}
    {@render course("Fall 2024", [
        '18.C06  — Linear Algebra and Optimization',
        '6.1010  — Fundamentals of Programming',
        'CC.5111 — Principles of Chemical Science',
        'CC.110  — Becoming Human: Ancient Greek Perspectives on the Good Life',
        '6.2020  — Electronics Project Laboratory'
    ])}
    {@render course("IAP subjects", [
        '18.063  — Matrix Calculus',
        '6.S191  — Introduction to Deep Learning',
        '6.S183  — A Practical Introduction to Diffusion Models',
        '6.S086  — Elementary Category Theory and Type Theory',
    ])}
    {@render course("ASEs", [
        '6.1200  — Mathematics for Computer Science',
        '18.03   — Differential Equations',
        '18.02   — Multivariable Calculus/Calculus II',
        '6.100A  — Introduction to Computer Science Programming in Python',
    ])}
</tbody></table>
{/if}
<style>
    * {
        line-height: 2em;
    }

    /* a {
        color: var(--green);
    } */

    h2 {
        font-size: 1.5em;
        color: var(--lavender);
        padding-bottom: 1em;
        padding-top: 1em;
    }
    
    .year {
        text-align: right;
        /* padding-right: 3em; */
        color: var(--subtext-0);
    }
    
    td {
        padding: 1em;
        border-block-style: var(--tw-border-style);
        border-block-width: 1px;
        border-color: var(--surface-1);
    }

    tr {
        border: 1px;
    }

    .category:hover {
        cursor: pointer;
        color: var(--green);
    }
</style>
