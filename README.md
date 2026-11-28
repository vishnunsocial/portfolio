# portfolio
import React, { useState, useMemo } from "react";
import {
  Film,
  Sparkles,
  Layers,
  Phone,
  Mail,
  Linkedin,
  Play,
  ExternalLink,
  X,
  TrendingUp,
  Users,
  Award,
  Palette,
  CheckCircle2,
  ArrowUpRight,
  ArrowDown,
  FileText,
  Sun,
  Moon,
  Instagram,
  Camera,
} from "lucide-react";

/**
 * ============================================================================
 * VISHNU N — PORTFOLIO DATA & REAL INSTAGRAM SHOWCASE LINKS
 * ============================================================================
 */

const PROFILE_DATA = {
  name: "VISHNU N",
  roleLine:
    "Social Media Manager  |  Content Creator  |  Videographer & Visual Storyteller",
  location: "Ras Al Khaimah & Dubai, UAE",
  phone: "+971 50-502-5989",
  email: "vishnunsocial@gmail.com",
  linkedinUrl: "https://www.linkedin.com/in/vishnu-n-/",
  aboutSummary:
    "Creative, results-driven Social Media Manager and Content Creator with 4+ years of experience crafting high-retention video content, visual narratives, and performance-led social campaigns across the UAE and India. Currently leading social media and content production at Craftspot Designs (Ras Al Khaimah), bridging cinematic videography, strategic brand storytelling, and measurable ROI.",
  impactMetrics: [
    {
      value: "AED 1M+",
      label: "Client Revenue",
      detail: "Driven via content + paid funnels",
      icon: TrendingUp,
    },
    {
      value: "60% YoY",
      label: "Engagement Lift",
      detail: "Sustained multi-channel growth",
      icon: Sparkles,
    },
    {
      value: "30+",
      label: "Regional Influencers",
      detail: "UAE & cross-market collabs",
      icon: Users,
    },
    {
      value: "6 Niches",
      label: "Active Verticals",
      detail: "30+ live Instagram showcases",
      icon: Award,
    },
  ],
};

// Account-level metadata & "View More" Instagram account destinations
const CATEGORY_CONFIG = {
  "RAKEZ Co-Working": {
    handle: "@compasscoworking",
    accountName: "Compass by RAKEZ",
    accountUrl: "https://www.instagram.com/compasscoworking/",
    description:
      "Community-driven workspace culture, founder spotlights, and modern co-working storytelling in Ras Al Khaimah.",
    gradientClass: "from-[#1e1b4b] via-[#0369a1] to-[#0d9488]",
    badgeClass: "bg-cyan-500/15 text-cyan-700 dark:text-cyan-300 border-cyan-500/30",
  },
  "RAK DOK": {
    handle: "@rakdok.ae",
    accountName: "RAK Department of Knowledge",
    accountUrl: "https://www.instagram.com/rakdok.ae/",
    description:
      "Institutional credibility, public awareness, and clear educational communication for Ras Al Khaimah's education ecosystem.",
    gradientClass: "from-[#1e1b4b] via-[#3730a3] to-[#7c3aed]",
    badgeClass: "bg-purple-500/15 text-purple-700 dark:text-purple-300 border-purple-500/30",
  },
  Events: {
    handle: "@craftspotdesigns",
    accountName: "RAK Energy Summit & Live Events",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    description:
      "High-energy live event coverage, same-day highlight reels, speaker soundbites, and VIP atmosphere capture.",
    gradientClass: "from-[#701a75] via-[#be185d] to-[#ea580c]",
    badgeClass: "bg-pink-500/15 text-pink-700 dark:text-pink-300 border-pink-500/30",
  },
  Agency: {
    handle: "@craftspotdesigns",
    accountName: "Craftspot Designs (Official)",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    description:
      "Building Craftspot Designs' official agency channels—behind-the-scenes shoot reels, creative breakdowns, and trend-led edits.",
    gradientClass: "from-[#4c1d95] via-[#be185d] to-[#fb7185]",
    badgeClass: "bg-rose-500/15 text-rose-700 dark:text-rose-300 border-rose-500/30",
  },
  Education: {
    handle: "@rakdok.ae",
    accountName: "Education & Academic Initiatives",
    accountUrl: "https://www.instagram.com/rakdok.ae/",
    description:
      "Student engagement, academic showcases, and trust-building visual storytelling for learners, educators, and families.",
    gradientClass: "from-[#0f172a] via-[#0284c7] to-[#06b6d4]",
    badgeClass: "bg-sky-500/15 text-sky-700 dark:text-sky-300 border-sky-500/30",
  },
  "Real Estate": {
    handle: "@craftspotdesigns",
    accountName: "UAE Real Estate & Property Reels",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    description:
      "High-impact property reels engineered with strong visual hooks, spatial pacing, and lifestyle framing for maximum reach.",
    gradientClass: "from-[#311042] via-[#7e22ce] to-[#22d3ee]",
    badgeClass: "bg-fuchsia-500/15 text-fuchsia-700 dark:text-fuchsia-300 border-fuchsia-500/30",
  },
};

const PORTFOLIO_CATEGORIES = [
  "All",
  "RAKEZ Co-Working",
  "RAK DOK",
  "Events",
  "Agency",
  "Education",
  "Real Estate",
];

const PORTFOLIO_ITEMS = [
  // ======================== 01. RAKEZ CO-WORKING (5) ========================
  {
    id: "rakez-01",
    indexLabel: "01",
    category: "RAKEZ Co-Working",
    formatTag: "IG POST / REEL",
    title: "Compass by RAKEZ — Co-Working Community Showcase",
    client: "Compass by RAKEZ",
    accountHandle: "@compasscoworking",
    accountUrl: "https://www.instagram.com/compasscoworking/",
    postUrl: "https://www.instagram.com/p/DcV-lNkEbfG/?hl=en",
    summary:
      "Highlighting the collaborative workspace atmosphere, founder energy, and modern amenities at Compass by RAKEZ.",
  },
  {
    id: "rakez-02",
    indexLabel: "02",
    category: "RAKEZ Co-Working",
    formatTag: "IG POST / REEL",
    title: "Workspace Lifestyle & Entrepreneur Spotlights",
    client: "Compass by RAKEZ",
    accountHandle: "@compasscoworking",
    accountUrl: "https://www.instagram.com/compasscoworking/",
    postUrl: "https://www.instagram.com/p/DanWs70DIkj/?hl=en",
    summary:
      "Story-driven vertical visual capturing daily productivity, networking lounges, and startup culture.",
  },
  {
    id: "rakez-03",
    indexLabel: "03",
    category: "RAKEZ Co-Working",
    formatTag: "IG POST / REEL",
    title: "Modern Business Hub & Creator Space",
    client: "Compass by RAKEZ",
    accountHandle: "@compasscoworking",
    accountUrl: "https://www.instagram.com/compasscoworking/",
    postUrl: "https://www.instagram.com/p/DW1Y6VbDowt/?hl=en",
    summary:
      "Crisp walkthrough framing designed to attract freelancers, founders, and growing UAE businesses.",
  },
  {
    id: "rakez-04",
    indexLabel: "04",
    category: "RAKEZ Co-Working",
    formatTag: "IG POST / REEL",
    title: "Community Events & Networking Moments",
    client: "Compass by RAKEZ",
    accountHandle: "@compasscoworking",
    accountUrl: "https://www.instagram.com/compasscoworking/",
    postUrl: "https://www.instagram.com/p/DZ2PlRkAf28/?hl=en",
    summary:
      "Capturing live member connections, knowledge sessions, and vibrant community engagement.",
  },
  {
    id: "rakez-05",
    indexLabel: "05",
    category: "RAKEZ Co-Working",
    formatTag: "IG POST / REEL",
    title: "Flexible Workspaces in Ras Al Khaimah",
    client: "Compass by RAKEZ",
    accountHandle: "@compasscoworking",
    accountUrl: "https://www.instagram.com/compasscoworking/",
    postUrl: "https://www.instagram.com/p/DZXlvaoFF_n/?hl=en",
    summary:
      "Clean, brand-aligned visual storytelling showcasing flexible desk and office solutions.",
  },

  // ======================== 02. RAK DOK (5) ========================
  {
    id: "rakdok-01",
    indexLabel: "01",
    category: "RAK DOK",
    formatTag: "IG CAROUSEL / POST",
    title: "RAK Department of Knowledge — Ecosystem Update",
    client: "RAK DOK",
    accountHandle: "@rakdok.ae",
    accountUrl: "https://www.instagram.com/rakdok.ae/",
    postUrl: "https://www.instagram.com/p/Ded6c0vDYBE/?hl=en&img_index=1",
    summary:
      "Structured, public-sector visual communication delivering key knowledge-sector updates with clarity.",
  },
  {
    id: "rakdok-02",
    indexLabel: "02",
    category: "RAK DOK",
    formatTag: "IG POST / REEL",
    title: "Public Education & Institutional Storytelling",
    client: "RAK DOK",
    accountHandle: "@rakdok.ae",
    accountUrl: "https://www.instagram.com/rakdok.ae/",
    postUrl: "https://www.instagram.com/p/Ddn_h4-MRiZ/?hl=en",
    summary:
      "Authoritative yet approachable social storytelling aligned with government communication standards.",
  },
  {
    id: "rakdok-03",
    indexLabel: "03",
    category: "RAK DOK",
    formatTag: "IG POST / REEL",
    title: "Knowledge Sector Initiatives & Highlights",
    client: "RAK DOK",
    accountHandle: "@rakdok.ae",
    accountUrl: "https://www.instagram.com/rakdok.ae/",
    postUrl: "https://www.instagram.com/p/DdietCBtcSB/?hl=en",
    summary:
      "Clean visual hierarchy and concise messaging engineered for high public trust and readability.",
  },
  {
    id: "rakdok-04",
    indexLabel: "04",
    category: "RAK DOK",
    formatTag: "IG POST / REEL",
    title: "Community & Academic Excellence Feature",
    client: "RAK DOK",
    accountHandle: "@rakdok.ae",
    accountUrl: "https://www.instagram.com/rakdok.ae/",
    postUrl: "https://www.instagram.com/p/DfaQ8jDtGf9/?hl=en",
    summary:
      "Highlighting educational milestones and regional initiatives across Ras Al Khaimah.",
  },
  {
    id: "rakdok-05",
    indexLabel: "05",
    category: "RAK DOK",
    formatTag: "IG POST / REEL",
    title: "RAK DOK — Strategic Outreach & Awareness",
    client: "RAK DOK",
    accountHandle: "@rakdok.ae",
    accountUrl: "https://www.instagram.com/rakdok.ae/",
    postUrl: "https://www.instagram.com/p/DdBjm0mNaMP/?hl=en",
    summary:
      "Cohesive visual post design and social formatting built for cross-community engagement.",
  },

  // ======================== 03. EVENTS (5) ========================
  {
    id: "events-01",
    indexLabel: "01",
    category: "Events",
    formatTag: "EVENT COVERAGE",
    title: "Live Summit & Event Highlight Production",
    client: "Events & Summits",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/p/Dck1wGJKEhl/?hl=en",
    summary:
      "Dynamic on-ground event filming capturing keynote moments, stage energy, and audience engagement.",
  },
  {
    id: "events-02",
    indexLabel: "02",
    category: "Events",
    formatTag: "EVENT RECAP",
    title: "Corporate Activation & VIP Atmosphere",
    client: "Events & Summits",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/p/DdJVSlCKtEY/?hl=en",
    summary:
      "Fast-paced recap storytelling with rhythmic cuts and crisp visual framing.",
  },
  {
    id: "events-03",
    indexLabel: "03",
    category: "Events",
    formatTag: "EVENT REEL",
    title: "Speaker Soundbites & Panel Highlights",
    client: "Events & Summits",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/p/DdYRISLKXY3/?hl=en",
    summary:
      "Multi-angle coverage distilling key summit discussions into shareable social video moments.",
  },
  {
    id: "events-04",
    indexLabel: "04",
    category: "Events",
    formatTag: "EVENT COVERAGE",
    title: "Live Experience & Crowd Energy Reel",
    client: "Events & Summits",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/p/DaCuUnetI5H/?hl=en",
    summary:
      "High-retention vertical edit bringing viewers right into the heart of the live event.",
  },
  {
    id: "events-05",
    indexLabel: "05",
    category: "Events",
    formatTag: "EVENT RECAP",
    title: "End-to-End Event Visual Documentation",
    client: "Events & Summits",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/p/DYo-Lz1NMmg/?hl=en",
    summary:
      "Polished event storytelling combining wide venue shots, close-up reactions, and clean pacing.",
  },

  // ======================== 04. AGENCY (5) ========================
  {
    id: "agency-01",
    indexLabel: "01",
    category: "Agency",
    formatTag: "IG REEL",
    title: "Craftspot Designs — Creative Production Reel",
    client: "Craftspot Designs",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/reel/DeduDEEkq_v/?hl=en",
    summary:
      "Behind-the-lens agency storytelling showcasing Craftspot's creative workflow and videography craft.",
  },
  {
    id: "agency-02",
    indexLabel: "02",
    category: "Agency",
    formatTag: "IG REEL",
    title: "Agency Culture & Trend-Led Visual Edit",
    client: "Craftspot Designs",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/reel/DemGnWakXi8/?hl=en",
    summary:
      "High-energy reel built for Craftspot Designs' official channel to drive organic discovery and engagement.",
  },
  {
    id: "agency-03",
    indexLabel: "03",
    category: "Agency",
    formatTag: "IG POST / REEL",
    title: "Brand Storytelling & Creative Direction Showcase",
    client: "Craftspot Designs",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/p/DYjJpbsItVV/?hl=en",
    summary:
      "Demonstrating visual strategy, aesthetic consistency, and social-first creative execution.",
  },
  {
    id: "agency-04",
    indexLabel: "04",
    category: "Agency",
    formatTag: "IG POST / REEL",
    title: "Craftspot Portfolio & Client Impact Feature",
    client: "Craftspot Designs",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/p/DY7HEfLgiEC/?hl=en",
    summary:
      "Positioning Craftspot Designs as a go-to creative and social media powerhouse in Ras Al Khaimah.",
  },
  {
    id: "agency-05",
    indexLabel: "05",
    category: "Agency",
    formatTag: "IG POST / REEL",
    title: "Behind-the-Scenes Shoot & Editing Breakdown",
    client: "Craftspot Designs",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/p/DW6gLkBgavW/?hl=en",
    summary:
      "Showing real production craft from camera setup to final social-ready delivery.",
  },

  // ======================== 05. EDUCATION (5) ========================
  {
    id: "edu-01",
    indexLabel: "01",
    category: "Education",
    formatTag: "IG POST / REEL",
    title: "Student Engagement & Learning Stories",
    client: "Education Sector",
    accountHandle: "@rakdok.ae",
    accountUrl: "https://www.instagram.com/rakdok.ae/",
    postUrl: "https://www.instagram.com/p/Dc0JYviDJ2q/",
    summary:
      "Relatable educational storytelling designed to inspire students and build trust with parents.",
  },
  {
    id: "edu-02",
    indexLabel: "02",
    category: "Education",
    formatTag: "IG POST / REEL",
    title: "Academic Programs & Campus Showcase",
    client: "Education Sector",
    accountHandle: "@rakdok.ae",
    accountUrl: "https://www.instagram.com/rakdok.ae/",
    postUrl: "https://www.instagram.com/p/Dc22FRrAGx8/",
    summary:
      "Clear visual communication highlighting learning environments, educators, and student milestones.",
  },
  {
    id: "edu-03",
    indexLabel: "03",
    category: "Education",
    formatTag: "IG CAROUSEL",
    title: "Educational Guide & Informational Carousel",
    client: "Education Sector",
    accountHandle: "@rakdok.ae",
    accountUrl: "https://www.instagram.com/rakdok.ae/",
    postUrl: "https://www.instagram.com/p/DcDnA8UiQLC/?img_index=1",
    summary:
      "Swipeable multi-slide visual storytelling structured for high saves and clear information delivery.",
  },
  {
    id: "edu-04",
    indexLabel: "04",
    category: "Education",
    formatTag: "IG CAROUSEL",
    title: "Structured Academic Insights & Highlights",
    client: "Education Sector",
    accountHandle: "@rakdok.ae",
    accountUrl: "https://www.instagram.com/rakdok.ae/",
    postUrl: "https://www.instagram.com/p/Dc2-pbtFR6e/?img_index=1",
    summary:
      "Clean typographic layout and engaging visuals tailored for students and families.",
  },
  {
    id: "edu-05",
    indexLabel: "05",
    category: "Education",
    formatTag: "IG REEL",
    title: "Campus Life & Learning Energy Reel",
    client: "Education Sector",
    accountHandle: "@rakdok.ae",
    accountUrl: "https://www.instagram.com/rakdok.ae/",
    postUrl: "https://www.instagram.com/reel/DNOPSRcOTZS/",
    summary:
      "Dynamic vertical video capturing classroom moments, student energy, and educational impact.",
  },

  // ======================== 06. REAL ESTATE (5) ========================
  {
    id: "re-01",
    indexLabel: "01",
    category: "Real Estate",
    formatTag: "PROPERTY POST",
    title: "Luxury Property & Architectural Showcase",
    client: "UAE Real Estate",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/p/Ded8NgASjLN/",
    summary:
      "High-impact property presentation engineered for strong visual hooks and buyer interest.",
  },
  {
    id: "re-02",
    indexLabel: "02",
    category: "Real Estate",
    formatTag: "PROPERTY POST",
    title: "Modern Living & Waterfront Lifestyle Feature",
    client: "UAE Real Estate",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/p/DcWYi-TNuiR/",
    summary:
      "Showcasing interior details, community lifestyle, and investment appeal across Ras Al Khaimah.",
  },
  {
    id: "re-03",
    indexLabel: "03",
    category: "Real Estate",
    formatTag: "PROPERTY POST",
    title: "Residential Space & Design Walkthrough",
    client: "UAE Real Estate",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/p/DdEg5k-N1S5/",
    summary:
      "Clean composition and lifestyle framing built to stop the scroll in competitive property feeds.",
  },
  {
    id: "re-04",
    indexLabel: "04",
    category: "Real Estate",
    formatTag: "VIRAL REEL",
    title: "Cinematic Property Tour Reel",
    client: "UAE Real Estate",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/reel/DasdCKgiHU7/",
    summary:
      "Smooth camera movement, strong opening 3-second hook, and rhythmic pacing for maximum reel reach.",
  },
  {
    id: "re-05",
    indexLabel: "05",
    category: "Real Estate",
    formatTag: "VIRAL REEL",
    title: "High-Retention Real Estate Showcase Reel",
    client: "UAE Real Estate",
    accountHandle: "@craftspotdesigns",
    accountUrl: "https://www.instagram.com/craftspotdesigns/",
    postUrl: "https://www.instagram.com/reel/DbQc2LVglrI/",
    summary:
      "Performance-focused property video combining spatial storytelling with lead-driving calls to action.",
  },
];

const GRAPHIC_DESIGN_PILLARS = [
  {
    title: "Social Media Carousel & Grid Systems",
    stat: "Swipe-Worthy Feeds",
    description:
      "Educational multi-slide carousels, cohesive Instagram grid layouts, story templates, and branded highlight covers crafted for saves and shares.",
    deliverables: ["Carousel Layouts", "Grid & Story Templates", "Highlight Cover Kits"],
  },
  {
    title: "Brand Identity & Visual Refresh",
    stat: "+40% Recognition Lift",
    description:
      "Visual identity modernization across typography, color systems, and brand guidelines—including identity refreshes that lifted brand recognition by 40%.",
    deliverables: ["Visual Direction", "Color & Type Systems", "Brand Style Guides"],
  },
  {
    title: "Campaign & Paid Social Creatives",
    stat: "Conversion-Ready",
    description:
      "High-CTR static and motion-ready ad creatives for Meta and TikTok, alongside event visuals and promotional assets aligned with campaign goals.",
    deliverables: ["Paid Social Ad Creatives", "Event & Promo Visuals", "Launch Collateral"],
  },
];

const CASE_STUDIES = [
  {
    number: "01",
    title: "Compass by RAKEZ — Co-Working Community & Space Storytelling",
    tag: "Co-Working & Ecosystem",
    challenge:
      "Showcase Ras Al Khaimah's co-working spaces in a modern, dynamic way that resonates with startups, freelancers, and global entrepreneurs.",
    execution:
      "Produced crisp, story-driven video reels and structured social media content highlighting workspace energy, community networking, and founder/creator life.",
    outcome:
      "Elevated brand perception and delivered consistent, high-engagement visual assets praised by stakeholders for creativity and precision.",
  },
  {
    number: "02",
    title: "RAK Department of Knowledge (RAK DOK) — Public-Sector Digital Presence",
    tag: "Public Sector & Education",
    challenge:
      "Translate institutional initiatives and knowledge-sector updates into accessible, visually cohesive digital communications.",
    execution:
      "Developed clean, authoritative visual templates, structured content pillars, and precision-edited video and design assets aligned with public-sector standards.",
    outcome:
      "Strengthened public clarity, cross-platform visual consistency, and audience engagement across key announcements.",
  },
  {
    number: "03",
    title: "Craftspot Designs — Agency Social Media & Content Engine",
    tag: "Official Agency Channels",
    challenge:
      "Grow Craftspot Designs' own brand visibility and showcase in-house videography and creative capabilities directly on the agency's social accounts.",
    execution:
      "Managed end-to-end content creation for Craftspot's official brand accounts—combining behind-the-scenes shoot reels, trend-led edits, and design carousels.",
    outcome:
      "Increased inbound client visibility and established Craftspot's official social channels as a live showcase of creative execution.",
  },
  {
    number: "04",
    title: "Real Estate & Hospitality Growth — High-ROI Content + Paid Funnel",
    tag: "Revenue & Performance",
    challenge:
      "Drive qualified property leads and hospitality bookings on a lean marketing budget in Ras Al Khaimah.",
    execution:
      "Paired hook-first property and hospitality reels plus 30+ regional influencer collaborations with data-optimized Meta and TikTok ad campaigns.",
    outcome:
      "Generated AED 1M+ in revenue on AED 30,000 ad spend while growing overall social engagement by 60% YoY.",
  },
];

// Updated Toolbox: Photoshop & Illustrator removed; DaVinci Resolve added
const TOOLBOX_STICKERS = [
  {
    name: "DaVinci Resolve",
    category: "Video & Color Grading",
    badgeStyle: "bg-slate-900 text-cyan-200 border-cyan-500/40",
    howIUseIt:
      "Cinematic color grading, skin-tone balancing, clean audio mastering, and polished timeline editing for real estate, events, and brand films.",
  },
  {
    name: "CapCut Pro",
    category: "Reels & Short-Form",
    badgeStyle: "bg-zinc-900 text-white border-zinc-700",
    howIUseIt:
      "Fast vertical pacing, dynamic speed ramps, animated captions, beat-synced transitions, and trend-ready cuts for Instagram Reels and TikTok.",
  },
  {
    name: "Premiere Pro",
    category: "Video Editing",
    badgeStyle: "bg-indigo-950 text-indigo-200 border-indigo-500/40",
    howIUseIt:
      "Multi-clip storytelling, structured campaign edits, sound design, and multi-aspect-ratio exports across social platforms.",
  },
  {
    name: "Canva",
    category: "Graphic Design",
    badgeStyle: "bg-cyan-950 text-cyan-200 border-cyan-500/40",
    howIUseIt:
      "Designing swipeable educational carousels, cohesive Instagram grid layouts, story templates, and campaign key visuals at speed.",
  },
  {
    name: "Meta Business Suite",
    category: "Social & Analytics",
    badgeStyle: "bg-blue-950 text-blue-200 border-blue-500/40",
    howIUseIt:
      "Scheduling across Instagram & Facebook, tracking watch-time retention and reach, and optimizing creative performance for paid campaigns.",
  },
  {
    name: "TikTok Ads Manager",
    category: "Social & Analytics",
    badgeStyle: "bg-fuchsia-950 text-fuchsia-200 border-fuchsia-500/40",
    howIUseIt:
      "Testing 3-second hook variations, short-form ad creatives, and performance signals to drive cost-efficient reach and leads.",
  },
  {
    name: "Google Analytics",
    category: "Social & Analytics",
    badgeStyle: "bg-orange-950 text-orange-200 border-orange-500/40",
    howIUseIt:
      "Connecting social traffic and campaign UTMs to downstream landing-page engagement and conversion outcomes.",
  },
  {
    name: "Notion",
    category: "Content Systems",
    badgeStyle: "bg-neutral-900 text-neutral-200 border-neutral-600/50",
    howIUseIt:
      "Managing monthly content calendars, shoot shot-lists, hook banks, influencer briefs, and campaign trackers in one hub.",
  },
  {
    name: "ChatGPT",
    category: "AI Workflow",
    badgeStyle: "bg-emerald-950 text-emerald-200 border-emerald-500/40",
    howIUseIt:
      "Brainstorming 3-second reel hooks, structuring video scripts, refining caption angles, and mapping out content pillars faster.",
  },
  {
    name: "Google Gemini",
    category: "AI Workflow",
    badgeStyle: "bg-violet-950 text-violet-200 border-violet-500/40",
    howIUseIt:
      "Synthesizing campaign research, exploring creative angles, and accelerating ideation across multi-niche social calendars.",
  },
  {
    name: "Midjourney",
    category: "AI Workflow",
    badgeStyle: "bg-purple-950 text-purple-200 border-purple-500/40",
    howIUseIt:
      "Generating visual moodboards, set concepts, and stylized backgrounds before shooting on location.",
  },
  {
    name: "Runway ML",
    category: "AI Video",
    badgeStyle: "bg-rose-950 text-rose-200 border-rose-500/40",
    howIUseIt:
      "AI-assisted video cleanup, generative b-roll transitions, and visual experimentation for high-impact social reels.",
  },
];

export default function App() {
  const [activeCategory, setActiveCategory] = useState("All");
  const [selectedItem, setSelectedItem] = useState(null);
  const [selectedTool, setSelectedTool] = useState(TOOLBOX_STICKERS[0]);
  const [isDarkMode, setIsDarkMode] = useState(false);
  const [showResumeModal, setShowResumeModal] = useState(false);
  const [customThumbnails, setCustomThumbnails] = useState({});
  const [failedThumbnails, setFailedThumbnails] = useState({});
  const [editingThumbId, setEditingThumbId] = useState(null);
  const [thumbInputDraft, setThumbInputDraft] = useState("");

  // Extract Instagram shortcode from post/reel URL to resolve direct media cover URL
  const getInstagramMediaCover = (postUrl) => {
    const match = postUrl.match(/instagram\.com\/(?:p|reel)\/([^/?#&]+)/i);
    if (!match || !match[1]) return null;
    return `https://www.instagram.com/p/${match[1]}/media/?size=l`;
  };

  const resolveItemThumbnail = (item) => {
    if (customThumbnails[item.id]) return customThumbnails[item.id];
    if (item.thumbnailUrl) return item.thumbnailUrl;
    return getInstagramMediaCover(item.postUrl);
  };

  const handleSaveCustomThumbnail = (itemId) => {
    const trimmed = thumbInputDraft.trim();
    setCustomThumbnails((prev) => {
      const next = { ...prev };
      if (trimmed) {
        next[itemId] = trimmed;
      } else {
        delete next[itemId];
      }
      return next;
    });
    setFailedThumbnails((prev) => ({ ...prev, [itemId]: false }));
    setEditingThumbId(null);
    setThumbInputDraft("");
  };

  // Filter portfolio items by selected category tab
  // In "All", show 2 featured projects per category; in specific tabs, show all 5
  const filteredItems = useMemo(() => {
    if (activeCategory === "All") {
      const countsByCategory = {};
      return PORTFOLIO_ITEMS.filter((item) => {
        const currentCount = countsByCategory[item.category] || 0;
        if (currentCount < 2) {
          countsByCategory[item.category] = currentCount + 1;
          return true;
        }
        return false;
      });
    }
    return PORTFOLIO_ITEMS.filter((item) => item.category === activeCategory);
  }, [activeCategory]);

  // Active category metadata including the "View More" Instagram account link
  const activeBanner = useMemo(() => {
    if (activeCategory === "All") {
      return {
        heading: "Featured Highlights — 2 Top Projects per Vertical",
        subtext:
          "Showing 2 featured showcases from each of the 6 verticals. Click any category tab above to view all 5 projects in that niche.",
        accountName: "Craftspot Designs Official",
        handle: "@craftspotdesigns",
        accountUrl: "https://www.instagram.com/craftspotdesigns/",
      };
    }
    const cfg = CATEGORY_CONFIG[activeCategory];
    return {
      heading: activeCategory,
      subtext: cfg.description,
      accountName: cfg.accountName,
      handle: cfg.handle,
      accountUrl: cfg.accountUrl,
    };
  }, [activeCategory]);

  return (
    <div className={isDarkMode ? "dark" : ""}>
      <div className="min-h-screen bg-[#FAF8F5] text-[#141318] transition-colors duration-300 selection:bg-pink-500/20 selection:text-pink-700 dark:bg-[#0B0719] dark:text-slate-100 dark:selection:bg-pink-500/30 dark:selection:text-pink-200 overflow-x-hidden">
        {/* Ambient Glows */}
        <div className="pointer-events-none fixed inset-0 overflow-hidden z-0">
          <div className="absolute -top-40 left-1/4 h-[380px] w-[380px] rounded-full bg-purple-500/10 blur-[130px] dark:bg-purple-600/20" />
          <div className="absolute top-1/3 -right-24 h-[340px] w-[340px] rounded-full bg-cyan-500/10 blur-[130px] dark:bg-cyan-500/15" />
          <div className="absolute bottom-0 left-1/3 h-[340px] w-[340px] rounded-full bg-pink-500/10 blur-[130px] dark:bg-pink-600/15" />
        </div>

        {/* TOP STICKY HEADER */}
        <header className="sticky top-0 z-40 border-b border-black/10 bg-[#FAF8F5]/90 backdrop-blur-xl dark:border-white/10 dark:bg-[#0B0719]/85">
          <div className="mx-auto flex max-w-6xl items-center justify-between gap-3 px-4 py-3.5 sm:px-6 lg:px-8">
            <a
              href="#top"
              className="group flex items-center gap-2.5 text-sm font-extrabold tracking-tight text-[#141318] dark:text-white"
            >
              <span className="flex h-8 w-8 items-center justify-center rounded-lg bg-gradient-to-tr from-purple-600 via-pink-500 to-cyan-400 text-xs font-black text-white shadow-sm">
                VN
              </span>
              <span className="flex items-center gap-1.5">
                <span>Vishnu N</span>
                <span className="hidden rounded-full border border-black/10 bg-black/[0.03] px-2 py-0.5 text-[11px] font-semibold text-neutral-600 sm:inline dark:border-white/10 dark:bg-white/5 dark:text-cyan-300">
                  Craftspot Designs
                </span>
              </span>
            </a>

            <nav
              aria-label="Primary Navigation"
              className="hidden items-center gap-7 text-xs font-bold uppercase tracking-wider text-neutral-600 md:flex dark:text-slate-300"
            >
              <a href="#works" className="transition hover:text-[#141318] dark:hover:text-cyan-300">
                Works
              </a>
              <a
                href="#case-studies"
                className="transition hover:text-[#141318] dark:hover:text-cyan-300"
              >
                Case Studies
              </a>
              <a href="#about" className="transition hover:text-[#141318] dark:hover:text-cyan-300">
                About &amp; Tools
              </a>
              <a
                href="#contact"
                className="transition hover:text-[#141318] dark:hover:text-cyan-300"
              >
                Contact
              </a>
            </nav>

            <div className="flex items-center gap-2.5">
              {/* Theme Switcher */}
              <button
                type="button"
                onClick={() => setIsDarkMode((prev) => !prev)}
                aria-label="Toggle between Editorial Light and Dark Creator Mode"
                className="inline-flex items-center gap-1.5 rounded-full border border-black/15 bg-white px-3 py-1.5 text-xs font-bold text-neutral-800 shadow-2xs transition hover:border-black/30 dark:border-white/15 dark:bg-[#140E2E] dark:text-slate-100 dark:hover:border-cyan-400/50"
              >
                {isDarkMode ? (
                  <>
                    <Sun className="h-3.5 w-3.5 text-amber-300" />
                    <span className="hidden sm:inline">Light Mode</span>
                  </>
                ) : (
                  <>
                    <Moon className="h-3.5 w-3.5 text-purple-600" />
                    <span className="hidden sm:inline">Dark Mode</span>
                  </>
                )}
              </button>

              <a
                href="#contact"
                className="inline-flex items-center gap-1 rounded-full bg-[#141318] px-3.5 py-1.5 text-xs font-bold text-white transition hover:bg-neutral-800 dark:bg-gradient-to-r dark:from-purple-600 dark:via-pink-500 dark:to-cyan-400 dark:hover:opacity-95"
              >
                <span>Get in Touch</span>
                <ArrowUpRight className="h-3.5 w-3.5" />
              </a>
            </div>
          </div>
        </header>

        <main id="top" className="relative z-10 mx-auto max-w-6xl px-4 pt-10 pb-20 sm:px-6 lg:px-8">
          {/* HERO SECTION */}
          <section className="rounded-3xl border border-black/10 bg-white p-6 shadow-sm sm:p-10 lg:p-12 dark:border-white/10 dark:bg-[#120C29]/90 dark:shadow-2xl">
            <div className="flex flex-wrap items-center justify-between gap-2 text-xs font-bold uppercase tracking-wider text-neutral-500 dark:text-cyan-300">
              <span className="inline-flex items-center gap-1.5">
                <Film className="h-3.5 w-3.5 text-pink-600 dark:text-cyan-400" />
                Social Media Manager · Content Creator · Videographer
              </span>
              <span>{PROFILE_DATA.location}</span>
            </div>

            <h1 className="mt-5 max-w-4xl text-3xl font-black tracking-tight text-[#141318] sm:text-5xl lg:text-[3.35rem] lg:leading-[1.08] dark:text-white">
              Crafting high-retention video, social storytelling &amp; visual campaigns that drive real growth.
            </h1>

            <p className="mt-5 max-w-3xl text-base leading-relaxed text-neutral-600 sm:text-lg dark:text-slate-300">
              I&apos;m <strong className="text-[#141318] dark:text-white">{PROFILE_DATA.name}</strong>, a
              content creator, videographer, and social media strategist with 4+ years of experience
              across <strong className="text-[#141318] dark:text-white">India and the UAE</strong>—currently
              producing video and social campaigns at{" "}
              <strong className="text-[#141318] dark:text-white">Craftspot Designs</strong> in Ras Al
              Khaimah &amp; Dubai.
            </p>

            {/* Primary CTA Buttons */}
            <div className="mt-7 flex flex-wrap items-center gap-3.5">
              <a
                href="#works"
                className="inline-flex items-center gap-2 rounded-full bg-[#141318] px-6 py-3 text-sm font-bold text-white transition hover:bg-neutral-800 dark:bg-gradient-to-r dark:from-purple-600 dark:via-pink-500 dark:to-cyan-400 dark:hover:opacity-95"
              >
                <span>Explore 30 Live Works</span>
                <ArrowDown className="h-4 w-4" />
              </a>

              <button
                type="button"
                onClick={() => setShowResumeModal(true)}
                className="inline-flex items-center gap-2 rounded-full border border-black/15 bg-[#FAF8F5] px-6 py-3 text-sm font-bold text-[#141318] transition hover:border-black/30 hover:bg-neutral-100 dark:border-white/15 dark:bg-white/5 dark:text-white dark:hover:bg-white/10"
              >
                <FileText className="h-4 w-4 text-pink-600 dark:text-cyan-300" />
                <span>CV / Resume Overview</span>
              </button>
            </div>

            {/* KPI Highlights Strip */}
            <div className="mt-10 grid grid-cols-2 gap-3.5 border-t border-black/10 pt-8 sm:grid-cols-4 dark:border-white/10">
              {PROFILE_DATA.impactMetrics.map((metric) => {
                const IconComponent = metric.icon;
                return (
                  <div
                    key={metric.label}
                    className="rounded-2xl border border-black/10 bg-[#FAF8F5] p-4 dark:border-white/10 dark:bg-[#0B0719]/80"
                  >
                    <div className="flex items-center justify-between">
                      <span className="text-[11px] font-bold uppercase tracking-wider text-neutral-500 dark:text-slate-400">
                        {metric.label}
                      </span>
                      <IconComponent className="h-4 w-4 text-pink-600 dark:text-cyan-400" />
                    </div>
                    <div className="mt-2 text-2xl font-black tracking-tight text-[#141318] sm:text-3xl dark:bg-gradient-to-r dark:from-white dark:via-cyan-200 dark:to-pink-200 dark:bg-clip-text dark:text-transparent">
                      {metric.value}
                    </div>
                    <p className="mt-1 text-xs text-neutral-500 dark:text-slate-400">
                      {metric.detail}
                    </p>
                  </div>
                );
              })}
            </div>
          </section>

          {/* INTERACTIVE PORTFOLIO SHOWCASE ("WORKS") */}
          <section id="works" className="mt-16 space-y-6">
            <div className="flex flex-col justify-between gap-2 sm:flex-row sm:items-end">
              <div>
                <p className="text-xs font-extrabold uppercase tracking-[0.2em] text-pink-600 dark:text-pink-400">
                  Portfolio Showcase · 6 Core Niches
                </p>
                <h2 className="mt-1 text-2xl font-black tracking-tight text-[#141318] sm:text-4xl dark:text-white">
                  Selected Reels, Posts &amp; Campaigns
                </h2>
              </div>
              <p className="text-xs font-medium text-neutral-500 dark:text-slate-400">
                Click any card to open the live Instagram post/reel or view the full account
              </p>
            </div>

            {/* Filterable Category Tabs */}
            <div
              role="tablist"
              aria-label="Portfolio niche filter"
              className="flex flex-wrap gap-2"
            >
              {PORTFOLIO_CATEGORIES.map((category) => {
                const isActive = activeCategory === category;
                return (
                  <button
                    key={category}
                    type="button"
                    role="tab"
                    aria-selected={isActive}
                    onClick={() => setActiveCategory(category)}
                    className={`rounded-full px-4 py-2 text-xs font-bold uppercase tracking-wider transition sm:text-sm ${
                      isActive
                        ? "bg-[#141318] text-white shadow-sm dark:bg-gradient-to-r dark:from-purple-600 dark:via-pink-500 dark:to-cyan-400 dark:shadow-lg dark:shadow-pink-500/20"
                        : "border border-black/10 bg-white text-neutral-700 hover:border-black/25 hover:text-[#141318] dark:border-white/10 dark:bg-[#120C29] dark:text-slate-300 dark:hover:border-white/25 dark:hover:text-white"
                    }`}
                  >
                    {category}
                  </button>
                );
              })}
            </div>

            {/* Active Category Banner + Account Link + Cards Grid */}
            <div className="rounded-3xl border border-black/10 bg-white p-5 shadow-sm sm:p-8 dark:border-white/15 dark:bg-[#120C29]">
              <div className="flex flex-col justify-between gap-4 border-b border-black/10 pb-6 sm:flex-row sm:items-center dark:border-white/10">
                <div className="max-w-2xl">
                  <div className="flex flex-wrap items-center gap-2">
                    <span className="inline-block rounded-md bg-black/[0.05] px-2.5 py-1 text-[11px] font-bold uppercase tracking-widest text-neutral-700 dark:bg-white/10 dark:text-cyan-300">
                      {filteredItems.length} Projects
                    </span>
                    <a
                      href={activeBanner.accountUrl}
                      target="_blank"
                      rel="noopener noreferrer"
                      className="inline-flex items-center gap-1 rounded-md bg-pink-500/10 px-2.5 py-1 text-[11px] font-bold text-pink-700 transition hover:bg-pink-500/20 dark:bg-pink-500/15 dark:text-pink-300"
                    >
                      <Instagram className="h-3 w-3" />
                      <span>{activeBanner.handle}</span>
                    </a>
                  </div>

                  <h3 className="mt-2.5 text-xl font-extrabold text-[#141318] sm:text-2xl dark:text-white">
                    {activeBanner.heading}
                  </h3>
                  <p className="mt-1 text-sm text-neutral-600 dark:text-slate-300">
                    {activeBanner.subtext}
                  </p>
                </div>

                {/* Top "View More on Instagram" Account CTA */}
                <a
                  href={activeBanner.accountUrl}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="inline-flex shrink-0 items-center justify-center gap-2 rounded-full border border-black/15 bg-[#FAF8F5] px-5 py-2.5 text-xs font-extrabold uppercase tracking-wider text-[#141318] transition hover:border-pink-500 hover:bg-pink-500/5 hover:text-pink-700 dark:border-white/15 dark:bg-[#0B0719] dark:text-white dark:hover:border-cyan-400 dark:hover:text-cyan-300"
                >
                  <Instagram className="h-4 w-4 text-pink-600 dark:text-pink-400" />
                  <span>View More ({activeBanner.handle})</span>
                  <ExternalLink className="h-3.5 w-3.5" />
                </a>
              </div>

              {/* Cards Grid */}
              <div className="mt-6 grid grid-cols-1 gap-5 sm:grid-cols-2 lg:grid-cols-3">
                {filteredItems.map((item) => {
                  const cfg = CATEGORY_CONFIG[item.category];
                  const thumbSrc = resolveItemThumbnail(item);
                  const showImage = Boolean(thumbSrc) && !failedThumbnails[item.id];
                  const isReel =
                    item.postUrl.includes("/reel/") ||
                    item.formatTag.toLowerCase().includes("reel");

                  return (
                    <article
                      key={item.id}
                      className="group flex flex-col justify-between overflow-hidden rounded-2xl border border-black/10 bg-[#FAF8F5] transition duration-200 hover:-translate-y-0.5 hover:border-black/25 hover:shadow-md dark:border-white/10 dark:bg-[#0B0719]/90 dark:hover:border-cyan-400/50"
                    >
                      <div>
                        {/* True 9:16 Vertical Reel / Post Thumbnail Frame */}
                        <a
                          href={item.postUrl}
                          target="_blank"
                          rel="noopener noreferrer"
                          aria-label={`Open ${item.title} on Instagram`}
                          className={`relative flex aspect-[9/16] w-full flex-col justify-between overflow-hidden bg-gradient-to-br ${cfg.gradientClass} p-4`}
                        >
                          {showImage && (
                            <img
                              src={thumbSrc}
                              alt={`${item.title} Instagram thumbnail`}
                              loading="lazy"
                              referrerPolicy="no-referrer"
                              onError={() =>
                                setFailedThumbnails((prev) => ({ ...prev, [item.id]: true }))
                              }
                              className="absolute inset-0 h-full w-full object-cover object-center transition duration-500 group-hover:scale-105"
                            />
                          )}

                          {/* Subtle readability vignette over thumbnail */}
                          <div className="pointer-events-none absolute inset-0 bg-gradient-to-t from-black/80 via-black/20 to-black/55" />

                          <div className="relative z-10 flex items-center justify-between">
                            <span className="rounded-md bg-black/60 px-2.5 py-1 text-xs font-extrabold tracking-wider text-white backdrop-blur-xs">
                              {item.indexLabel}
                            </span>
                            <span className="rounded-md bg-black/60 px-2.5 py-1 text-[11px] font-bold uppercase tracking-wider text-cyan-200 backdrop-blur-xs">
                              {isReel ? "▶ REEL" : "◻ POST"}
                            </span>
                          </div>

                          {/* Center Reel Play / Post Indicator */}
                          <div className="relative z-10 mx-auto flex flex-col items-center gap-2 text-center">
                            <div className="flex h-13 w-13 items-center justify-center rounded-full border border-white/45 bg-black/50 text-white shadow-lg backdrop-blur-xs transition duration-200 group-hover:scale-110 group-hover:bg-pink-600/85">
                              <Play className="h-5 w-5 fill-current translate-x-0.5" />
                            </div>
                            {!showImage && (
                              <span className="max-w-[190px] rounded-lg bg-black/45 px-2.5 py-1 text-[11px] font-bold leading-tight text-white/95 backdrop-blur-xs">
                                {item.title}
                              </span>
                            )}
                          </div>

                          <div className="relative z-10 flex items-center justify-between gap-2">
                            <span className="truncate rounded-full bg-black/60 px-2.5 py-0.5 text-[11px] font-semibold text-white/95 backdrop-blur-xs">
                              {item.client}
                            </span>
                            <span className="rounded-full bg-black/60 px-2.5 py-0.5 text-[10px] font-bold text-pink-200 backdrop-blur-xs">
                              {item.accountHandle}
                            </span>
                          </div>
                        </a>

                        {/* Card Body */}
                        <div className="p-5">
                          <div className="flex items-center justify-between gap-2">
                            <span
                              className={`inline-block rounded-full border px-2.5 py-0.5 text-[11px] font-semibold ${cfg.badgeClass}`}
                            >
                              {item.category}
                            </span>
                            <a
                              href={item.accountUrl}
                              target="_blank"
                              rel="noopener noreferrer"
                              className="text-[11px] font-bold text-neutral-500 transition hover:text-pink-600 dark:text-slate-400 dark:hover:text-cyan-300"
                            >
                              {item.accountHandle} ↗
                            </a>
                          </div>

                          <h4 className="mt-2.5 text-base font-bold leading-snug text-[#141318] dark:text-white">
                            <a
                              href={item.postUrl}
                              target="_blank"
                              rel="noopener noreferrer"
                              className="transition hover:text-pink-600 dark:hover:text-cyan-300"
                            >
                              {item.title}
                            </a>
                          </h4>

                          <p className="mt-2 text-xs leading-relaxed text-neutral-600 dark:text-slate-300">
                            {item.summary}
                          </p>
                        </div>
                      </div>

                      {/* Card Action Footer: Direct Instagram Link + Quick Details */}
                      <div className="flex items-center justify-between gap-2 border-t border-black/10 px-5 py-3 dark:border-white/10">
                        <a
                          href={item.postUrl}
                          target="_blank"
                          rel="noopener noreferrer"
                          className="inline-flex items-center gap-1.5 text-xs font-extrabold text-pink-600 transition hover:text-pink-700 dark:text-cyan-300 dark:hover:text-cyan-200"
                        >
                          <Instagram className="h-3.5 w-3.5" />
                          <span>Watch on Instagram</span>
                          <ExternalLink className="h-3 w-3" />
                        </a>

                        <button
                          type="button"
                          onClick={() => setSelectedItem(item)}
                          className="text-xs font-bold text-neutral-500 transition hover:text-[#141318] dark:text-slate-400 dark:hover:text-white"
                        >
                          Details
                        </button>
                      </div>
                    </article>
                  );
                })}
              </div>

              {/* Bottom "View More" Account CTA Banner */}
              <div className="mt-8 flex flex-col items-center justify-between gap-4 rounded-2xl border border-black/10 bg-[#FAF8F5] p-5 text-center sm:flex-row sm:text-left dark:border-white/10 dark:bg-[#0B0719]">
                <div>
                  <p className="text-xs font-extrabold uppercase tracking-wider text-pink-600 dark:text-cyan-300">
                    Want to see full feeds &amp; ongoing reels?
                  </p>
                  <p className="mt-0.5 text-sm font-bold text-[#141318] dark:text-white">
                    Explore more content directly on {activeBanner.accountName} ({activeBanner.handle})
                  </p>
                </div>
                <a
                  href={activeBanner.accountUrl}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="inline-flex items-center gap-2 rounded-full bg-[#141318] px-6 py-3 text-xs font-extrabold uppercase tracking-wider text-white transition hover:bg-neutral-800 dark:bg-gradient-to-r dark:from-purple-600 dark:via-pink-500 dark:to-cyan-400 dark:hover:opacity-95"
                >
                  <Instagram className="h-4 w-4" />
                  <span>View More on Instagram</span>
                  <ArrowUpRight className="h-4 w-4" />
                </a>
              </div>
            </div>
          </section>

          {/* GRAPHIC DESIGN & VISUAL BRANDING SECTION */}
          <section id="graphic-design" className="mt-16 space-y-6">
            <div className="flex flex-col justify-between gap-3 sm:flex-row sm:items-end">
              <div>
                <p className="text-xs font-extrabold uppercase tracking-[0.2em] text-purple-600 dark:text-cyan-400">
                  Graphic Design &amp; Visual Identity
                </p>
                <h2 className="mt-1 text-2xl font-black tracking-tight text-[#141318] sm:text-3xl dark:text-white">
                  Carousel Systems, Brand Refreshes &amp; Ad Creatives
                </h2>
              </div>
              <div className="inline-flex items-center gap-2 rounded-full border border-black/10 bg-white px-3.5 py-1.5 text-xs font-bold text-[#141318] dark:border-purple-400/30 dark:bg-purple-500/10 dark:text-purple-200">
                <Palette className="h-3.5 w-3.5 text-pink-600 dark:text-pink-400" />
                <span>+40% Brand Recognition on Identity Refresh</span>
              </div>
            </div>

            <div className="grid grid-cols-1 gap-5 md:grid-cols-3">
              {GRAPHIC_DESIGN_PILLARS.map((pillar) => (
                <div
                  key={pillar.title}
                  className="flex flex-col justify-between rounded-2xl border border-black/10 bg-white p-6 shadow-2xs dark:border-white/10 dark:bg-[#120C29]"
                >
                  <div>
                    <div className="flex items-center justify-between gap-2">
                      <span className="inline-flex h-9 w-9 items-center justify-center rounded-xl bg-black/[0.05] text-[#141318] dark:bg-white/10 dark:text-cyan-300">
                        <Layers className="h-4 w-4" />
                      </span>
                      <span className="rounded-full bg-pink-500/10 px-3 py-1 text-xs font-bold text-pink-700 dark:bg-pink-500/15 dark:text-pink-300">
                        {pillar.stat}
                      </span>
                    </div>

                    <h3 className="mt-4 text-lg font-bold text-[#141318] dark:text-white">
                      {pillar.title}
                    </h3>
                    <p className="mt-2 text-sm leading-relaxed text-neutral-600 dark:text-slate-300">
                      {pillar.description}
                    </p>
                  </div>

                  <ul className="mt-5 space-y-1.5 border-t border-black/10 pt-4 text-xs font-medium text-neutral-700 dark:border-white/10 dark:text-slate-300">
                    {pillar.deliverables.map((d) => (
                      <li key={d} className="flex items-center gap-2">
                        <CheckCircle2 className="h-3.5 w-3.5 shrink-0 text-emerald-600 dark:text-cyan-400" />
                        <span>{d}</span>
                      </li>
                    ))}
                  </ul>
                </div>
              ))}
            </div>
          </section>

          {/* SELECTED CASE STUDIES */}
          <section id="case-studies" className="mt-16 space-y-6">
            <div>
              <p className="text-xs font-extrabold uppercase tracking-[0.2em] text-pink-600 dark:text-pink-400">
                Selected Case Studies
              </p>
              <h2 className="mt-1 text-2xl font-black tracking-tight text-[#141318] sm:text-3xl dark:text-white">
                Concise Breakdowns — Challenge, Execution &amp; Outcome
              </h2>
            </div>

            <div className="grid grid-cols-1 gap-5 md:grid-cols-2">
              {CASE_STUDIES.map((cs) => (
                <div
                  key={cs.number}
                  className="rounded-2xl border border-black/10 bg-white p-6 shadow-2xs dark:border-white/10 dark:bg-[#120C29]"
                >
                  <div className="flex items-center justify-between gap-2">
                    <span className="text-lg font-black text-pink-600 dark:bg-gradient-to-r dark:from-cyan-400 dark:to-pink-400 dark:bg-clip-text dark:text-transparent">
                      CASE {cs.number}
                    </span>
                    <span className="rounded-full border border-black/10 bg-[#FAF8F5] px-3 py-0.5 text-xs font-semibold text-neutral-700 dark:border-white/10 dark:bg-white/5 dark:text-slate-300">
                      {cs.tag}
                    </span>
                  </div>

                  <h3 className="mt-3 text-lg font-bold text-[#141318] dark:text-white">
                    {cs.title}
                  </h3>

                  <dl className="mt-4 space-y-2.5 text-xs leading-relaxed sm:text-sm">
                    <div>
                      <dt className="text-[11px] font-extrabold uppercase tracking-wider text-neutral-500 dark:text-purple-300">
                        Challenge
                      </dt>
                      <dd className="mt-0.5 text-neutral-700 dark:text-slate-300">
                        {cs.challenge}
                      </dd>
                    </div>
                    <div>
                      <dt className="text-[11px] font-extrabold uppercase tracking-wider text-neutral-500 dark:text-cyan-300">
                        Execution
                      </dt>
                      <dd className="mt-0.5 text-neutral-700 dark:text-slate-300">
                        {cs.execution}
                      </dd>
                    </div>
                    <div className="rounded-xl border border-emerald-600/20 bg-emerald-500/[0.06] p-3 dark:border-emerald-400/20 dark:bg-emerald-500/10">
                      <dt className="text-[11px] font-extrabold uppercase tracking-wider text-emerald-700 dark:text-emerald-300">
                        Outcome
                      </dt>
                      <dd className="mt-0.5 font-semibold text-emerald-950 dark:text-emerald-100">
                        {cs.outcome}
                      </dd>
                    </div>
                  </dl>
                </div>
              ))}
            </div>
          </section>

          {/* ABOUT ME + INTERACTIVE "MY TOOLBOX" (WITH DAVINCI RESOLVE) */}
          <section id="about" className="mt-16 space-y-8">
            <div className="rounded-3xl border border-black/10 bg-white p-6 shadow-sm sm:p-10 dark:border-white/10 dark:bg-[#120C29]">
              <p className="text-xs font-extrabold uppercase tracking-[0.2em] text-pink-600 dark:text-cyan-400">
                About Me
              </p>
              <h2 className="mt-1 text-2xl font-black tracking-tight text-[#141318] sm:text-3xl dark:text-white">
                From India to Ras Al Khaimah &amp; Dubai — Visual Craft Meets Growth
              </h2>

              <div className="mt-5 grid grid-cols-1 gap-6 text-sm leading-relaxed text-neutral-700 md:grid-cols-2 sm:text-base dark:text-slate-300">
                <p>
                  My journey began in India where I built my foundation in visual storytelling,
                  video editing, and digital content—learning early how strong framing, clean
                  color, and relatable pacing hold attention in crowded feeds. Bringing that
                  creative discipline to{" "}
                  <strong className="text-[#141318] dark:text-white">
                    Ras Al Khaimah and Dubai
                  </strong>
                  , I&apos;ve partnered with brands across real estate, co-working, education,
                  events, and public-sector initiatives.
                </p>
                <p>
                  Today at{" "}
                  <strong className="text-[#141318] dark:text-white">Craftspot Designs</strong>, I
                  pair hands-on videography and editing in{" "}
                  <strong className="text-[#141318] dark:text-white">
                    DaVinci Resolve, CapCut Pro, and Premiere Pro
                  </strong>{" "}
                  with social media strategy and paid performance data so every reel and campaign
                  moves real business metrics.
                </p>
              </div>
            </div>

            {/* Interactive "My Toolbox" Sticker / Badge Grid */}
            <div className="rounded-3xl border border-black/10 bg-white p-6 shadow-sm sm:p-10 dark:border-white/10 dark:bg-[#120C29]">
              <div className="flex flex-col justify-between gap-2 sm:flex-row sm:items-end">
                <div>
                  <p className="text-xs font-extrabold uppercase tracking-[0.2em] text-purple-600 dark:text-pink-400">
                    My Toolbox · Interactive Stack
                  </p>
                  <h3 className="mt-1 text-xl font-black tracking-tight text-[#141318] sm:text-2xl dark:text-white">
                    Click any tool badge to see how I use it
                  </h3>
                </div>
                <span className="inline-flex items-center gap-1.5 text-xs font-medium text-neutral-500 dark:text-slate-400">
                  <Camera className="h-3.5 w-3.5 text-pink-600 dark:text-cyan-400" />
                  <span>DaVinci Resolve · CapCut Pro · Canva · AI Stack</span>
                </span>
              </div>

              <div className="mt-6 flex flex-wrap gap-2.5">
                {TOOLBOX_STICKERS.map((tool) => {
                  const isSelected = selectedTool?.name === tool.name;
                  return (
                    <button
                      key={tool.name}
                      type="button"
                      onClick={() => setSelectedTool(tool)}
                      className={`rounded-2xl border px-4 py-2.5 text-xs font-bold tracking-wide transition sm:text-sm ${
                        tool.badgeStyle
                      } ${
                        isSelected
                          ? "ring-2 ring-pink-500 ring-offset-2 ring-offset-white scale-[1.03] dark:ring-cyan-400 dark:ring-offset-[#120C29]"
                          : "opacity-90 hover:opacity-100 hover:-translate-y-0.5"
                      }`}
                    >
                      {tool.name}
                    </button>
                  );
                })}
              </div>

              {selectedTool && (
                <div className="mt-6 rounded-2xl border border-black/10 bg-[#FAF8F5] p-5 dark:border-white/10 dark:bg-[#0B0719]">
                  <div className="flex flex-wrap items-center gap-2.5">
                    <span className="text-base font-extrabold text-[#141318] dark:text-white">
                      {selectedTool.name}
                    </span>
                    <span className="rounded-full bg-black/[0.06] px-2.5 py-0.5 text-[11px] font-bold uppercase tracking-wider text-neutral-700 dark:bg-white/10 dark:text-cyan-300">
                      {selectedTool.category}
                    </span>
                  </div>
                  <p className="mt-2 text-sm leading-relaxed text-neutral-700 dark:text-slate-300">
                    {selectedTool.howIUseIt}
                  </p>
                </div>
              )}
            </div>
          </section>

          {/* CONTACT SECTION */}
          <section id="contact" className="mt-16">
            <div className="rounded-3xl border border-black/10 bg-white p-6 shadow-sm sm:p-10 dark:border-white/10 dark:bg-[#120C29]">
              <p className="text-xs font-extrabold uppercase tracking-[0.2em] text-pink-600 dark:text-cyan-400">
                Contact
              </p>
              <h2 className="mt-1 text-2xl font-black tracking-tight text-[#141318] sm:text-3xl dark:text-white">
                Let&apos;s build high-impact video &amp; social campaigns.
              </h2>
              <p className="mt-2 max-w-2xl text-sm text-neutral-600 sm:text-base dark:text-slate-300">
                Based in {PROFILE_DATA.location}—available for social media management, content
                creation, videography, and creative collaborations across the UAE.
              </p>

              <div className="mt-6 grid grid-cols-1 gap-4 sm:grid-cols-3">
                <a
                  href={`mailto:${PROFILE_DATA.email}`}
                  className="flex items-center gap-3 rounded-2xl border border-black/10 bg-[#FAF8F5] p-4 transition hover:border-black/25 dark:border-white/10 dark:bg-[#0B0719] dark:hover:border-cyan-400/50"
                >
                  <Mail className="h-5 w-5 shrink-0 text-pink-600 dark:text-cyan-400" />
                  <div className="min-w-0">
                    <div className="text-[11px] font-bold uppercase tracking-wider text-neutral-500 dark:text-slate-400">
                      Email
                    </div>
                    <div className="truncate text-sm font-bold text-[#141318] dark:text-white">
                      {PROFILE_DATA.email}
                    </div>
                  </div>
                </a>

                <a
                  href="tel:+971505025989"
                  className="flex items-center gap-3 rounded-2xl border border-black/10 bg-[#FAF8F5] p-4 transition hover:border-black/25 dark:border-white/10 dark:bg-[#0B0719] dark:hover:border-cyan-400/50"
                >
                  <Phone className="h-5 w-5 shrink-0 text-purple-600 dark:text-pink-400" />
                  <div>
                    <div className="text-[11px] font-bold uppercase tracking-wider text-neutral-500 dark:text-slate-400">
                      Phone / WhatsApp
                    </div>
                    <div className="text-sm font-bold text-[#141318] dark:text-white">
                      {PROFILE_DATA.phone}
                    </div>
                  </div>
                </a>

                <a
                  href={PROFILE_DATA.linkedinUrl}
                  target="_blank"
                  rel="noopener noreferrer"
                  className="flex items-center gap-3 rounded-2xl border border-black/10 bg-[#FAF8F5] p-4 transition hover:border-black/25 dark:border-white/10 dark:bg-[#0B0719] dark:hover:border-cyan-400/50"
                >
                  <Linkedin className="h-5 w-5 shrink-0 text-blue-600 dark:text-purple-400" />
                  <div className="min-w-0">
                    <div className="text-[11px] font-bold uppercase tracking-wider text-neutral-500 dark:text-slate-400">
                      LinkedIn
                    </div>
                    <div className="flex items-center gap-1 truncate text-sm font-bold text-[#141318] dark:text-white">
                      <span>linkedin.com/in/vishnu-n-</span>
                      <ExternalLink className="h-3.5 w-3.5 shrink-0" />
                    </div>
                  </div>
                </a>
              </div>
            </div>
          </section>
        </main>

        {/* FOOTER */}
        <footer className="relative z-10 border-t border-black/10 bg-white/80 py-7 dark:border-white/10 dark:bg-[#080514]">
          <div className="mx-auto flex max-w-6xl flex-col items-center justify-between gap-3 px-4 text-center text-xs text-neutral-600 sm:flex-row sm:px-6 sm:text-left lg:px-8 dark:text-slate-400">
            <div>
              <span className="font-bold text-[#141318] dark:text-white">{PROFILE_DATA.name}</span>{" "}
              — Social Media Manager, Content Creator &amp; Videographer ({PROFILE_DATA.location})
            </div>
            <div className="flex items-center gap-4">
              <a href="#works" className="hover:text-[#141318] dark:hover:text-cyan-300">
                Works
              </a>
              <span>·</span>
              <a href="#case-studies" className="hover:text-[#141318] dark:hover:text-cyan-300">
                Case Studies
              </a>
              <span>·</span>
              <a href="#about" className="hover:text-[#141318] dark:hover:text-cyan-300">
                About
              </a>
              <span>·</span>
              <a href="#contact" className="hover:text-[#141318] dark:hover:text-cyan-300">
                Contact
              </a>
            </div>
          </div>
        </footer>

        {/* PROJECT DETAIL MODAL */}
        {selectedItem && (
          <div
            role="dialog"
            aria-modal="true"
            aria-labelledby="project-modal-title"
            onClick={() => {
              setSelectedItem(null);
              setEditingThumbId(null);
            }}
            className="fixed inset-0 z-50 flex items-center justify-center bg-black/75 p-4 backdrop-blur-xs"
          >
            <div
              onClick={(e) => e.stopPropagation()}
              className="max-h-[90vh] w-full max-w-lg overflow-y-auto rounded-3xl border border-black/15 bg-white shadow-2xl dark:border-white/15 dark:bg-[#120C29]"
            >
              <div
                className={`relative flex aspect-[9/16] max-h-80 w-full items-end justify-between overflow-hidden bg-gradient-to-br ${
                  CATEGORY_CONFIG[selectedItem.category].gradientClass
                } p-6`}
              >
                {resolveItemThumbnail(selectedItem) && !failedThumbnails[selectedItem.id] && (
                  <img
                    src={resolveItemThumbnail(selectedItem)}
                    alt={selectedItem.title}
                    referrerPolicy="no-referrer"
                    className="absolute inset-0 h-full w-full object-cover object-center"
                  />
                )}
                <div className="pointer-events-none absolute inset-0 bg-gradient-to-t from-black/85 via-black/30 to-black/40" />

                <button
                  type="button"
                  onClick={() => {
                    setSelectedItem(null);
                    setEditingThumbId(null);
                  }}
                  aria-label="Close project modal"
                  className="absolute top-4 right-4 z-20 flex h-9 w-9 items-center justify-center rounded-full bg-black/65 text-white transition hover:bg-black/85"
                >
                  <X className="h-4 w-4" />
                </button>

                <div className="relative z-10">
                  <span className="rounded-md bg-black/60 px-2.5 py-1 text-xs font-bold uppercase tracking-wider text-cyan-200">
                    {selectedItem.category} · {selectedItem.formatTag}
                  </span>
                  <h3
                    id="project-modal-title"
                    className="mt-2 text-xl font-extrabold text-white"
                  >
                    {selectedItem.title}
                  </h3>
                </div>
              </div>

              <div className="space-y-4 p-6 text-sm">
                <div className="flex flex-wrap items-center justify-between gap-2 text-xs text-neutral-500 dark:text-slate-400">
                  <span>
                    Client:{" "}
                    <strong className="text-[#141318] dark:text-slate-200">
                      {selectedItem.client}
                    </strong>
                  </span>
                  <a
                    href={selectedItem.accountUrl}
                    target="_blank"
                    rel="noopener noreferrer"
                    className="font-bold text-pink-600 hover:underline dark:text-cyan-300"
                  >
                    Account: {selectedItem.accountHandle} ↗
                  </a>
                </div>

                <p className="text-sm leading-relaxed text-neutral-700 dark:text-slate-300">
                  {selectedItem.summary}
                </p>

                {/* Optional Direct Thumbnail Image URL Override */}
                <div className="rounded-2xl border border-black/10 bg-[#FAF8F5] p-3.5 dark:border-white/10 dark:bg-[#0B0719]">
                  {editingThumbId === selectedItem.id ? (
                    <div className="space-y-2">
                      <label className="block text-[11px] font-bold uppercase tracking-wider text-neutral-600 dark:text-slate-300">
                        Paste Direct Cover Image URL (9:16)
                      </label>
                      <div className="flex gap-2">
                        <input
                          type="url"
                          value={thumbInputDraft}
                          onChange={(e) => setThumbInputDraft(e.target.value)}
                          placeholder="https://..."
                          className="w-full rounded-xl border border-black/15 bg-white px-3 py-1.5 text-xs text-[#141318] outline-none focus:border-pink-500 dark:border-white/15 dark:bg-[#120C29] dark:text-white"
                        />
                        <button
                          type="button"
                          onClick={() => handleSaveCustomThumbnail(selectedItem.id)}
                          className="shrink-0 rounded-xl bg-[#141318] px-3 py-1.5 text-xs font-bold text-white dark:bg-cyan-500 dark:text-slate-950"
                        >
                          Save
                        </button>
                      </div>
                    </div>
                  ) : (
                    <div className="flex items-center justify-between gap-2 text-xs">
                      <span className="text-neutral-600 dark:text-slate-400">
                        {failedThumbnails[selectedItem.id] && !customThumbnails[selectedItem.id]
                          ? "Instagram blocked direct hotlink preview in browser."
                          : "Using 9:16 vertical cover frame."}
                      </span>
                      <button
                        type="button"
                        onClick={() => {
                          setEditingThumbId(selectedItem.id);
                          setThumbInputDraft(customThumbnails[selectedItem.id] || "");
                        }}
                        className="shrink-0 font-bold text-pink-600 hover:underline dark:text-cyan-300"
                      >
                        Set Cover URL
                      </button>
                    </div>
                  )}
                </div>

                <div className="flex flex-wrap items-center gap-3 pt-1">
                  <a
                    href={selectedItem.postUrl}
                    target="_blank"
                    rel="noopener noreferrer"
                    className="inline-flex flex-1 items-center justify-center gap-2 rounded-xl bg-[#141318] px-4 py-2.5 text-xs font-extrabold uppercase tracking-wider text-white transition hover:bg-neutral-800 dark:bg-gradient-to-r dark:from-purple-600 dark:via-pink-500 dark:to-cyan-400"
                  >
                    <Instagram className="h-4 w-4" />
                    <span>Open Post / Reel on Instagram</span>
                    <ExternalLink className="h-3.5 w-3.5" />
                  </a>

                  <a
                    href={selectedItem.accountUrl}
                    target="_blank"
                    rel="noopener noreferrer"
                    className="inline-flex items-center justify-center gap-1.5 rounded-xl border border-black/15 px-4 py-2.5 text-xs font-bold text-[#141318] transition hover:bg-neutral-100 dark:border-white/15 dark:text-slate-200 dark:hover:bg-white/5"
                  >
                    <span>View Account</span>
                    <ArrowUpRight className="h-3.5 w-3.5" />
                  </a>
                </div>
              </div>
            </div>
          </div>
        )}

        {/* RESUME / CV OVERVIEW MODAL */}
        {showResumeModal && (
          <div
            role="dialog"
            aria-modal="true"
            aria-labelledby="resume-modal-title"
            onClick={() => setShowResumeModal(false)}
            className="fixed inset-0 z-50 flex items-center justify-center bg-black/75 p-4 backdrop-blur-xs"
          >
            <div
              onClick={(e) => e.stopPropagation()}
              className="max-h-[90vh] w-full max-w-2xl overflow-y-auto rounded-3xl border border-black/15 bg-white p-6 shadow-2xl sm:p-8 dark:border-white/15 dark:bg-[#120C29]"
            >
              <div className="flex items-start justify-between gap-4 border-b border-black/10 pb-4 dark:border-white/10">
                <div>
                  <p className="text-xs font-extrabold uppercase tracking-wider text-pink-600 dark:text-cyan-300">
                    Curriculum Vitae · Summary
                  </p>
                  <h3
                    id="resume-modal-title"
                    className="mt-1 text-2xl font-black text-[#141318] dark:text-white"
                  >
                    {PROFILE_DATA.name}
                  </h3>
                  <p className="mt-0.5 text-xs font-semibold text-neutral-600 dark:text-slate-300">
                    {PROFILE_DATA.roleLine}
                  </p>
                </div>

                <button
                  type="button"
                  onClick={() => setShowResumeModal(false)}
                  aria-label="Close resume modal"
                  className="flex h-9 w-9 shrink-0 items-center justify-center rounded-full border border-black/10 bg-[#FAF8F5] text-neutral-700 transition hover:bg-neutral-200 dark:border-white/15 dark:bg-white/5 dark:text-slate-200 dark:hover:bg-white/10"
                >
                  <X className="h-4 w-4" />
                </button>
              </div>

              <div className="mt-5 space-y-4 text-xs leading-relaxed text-neutral-700 sm:text-sm dark:text-slate-300">
                <p>{PROFILE_DATA.aboutSummary}</p>

                <div>
                  <h4 className="font-bold uppercase tracking-wider text-xs text-[#141318] dark:text-cyan-300">
                    Core Highlights
                  </h4>
                  <ul className="mt-2 list-disc space-y-1 pl-5">
                    <li>Generated AED 1M+ in client revenue through content + paid funnels.</li>
                    <li>Scaled engagement by 60% YoY and collaborated with 30+ regional influencers.</li>
                    <li>
                      30 live Instagram showcases across RAKEZ Co-Working, RAK DOK, Events,
                      Craftspot Designs official channels, Education &amp; Real Estate.
                    </li>
                  </ul>
                </div>

                <div>
                  <h4 className="font-bold uppercase tracking-wider text-xs text-[#141318] dark:text-cyan-300">
                    Toolbox &amp; Software Stack
                  </h4>
                  <p className="mt-1">
                    {TOOLBOX_STICKERS.map((t) => t.name).join(" · ")}
                  </p>
                </div>
              </div>

              <div className="mt-6 flex flex-wrap items-center justify-end gap-3 border-t border-black/10 pt-4 dark:border-white/10">
                <button
                  type="button"
                  onClick={() => window.print()}
                  className="inline-flex items-center gap-2 rounded-xl bg-[#141318] px-4 py-2.5 text-xs font-bold uppercase tracking-wider text-white transition hover:bg-neutral-800 dark:bg-gradient-to-r dark:from-purple-600 dark:via-pink-500 dark:to-cyan-400"
                >
                  <FileText className="h-3.5 w-3.5" />
                  <span>Print / Save as PDF</span>
                </button>
                <button
                  type="button"
                  onClick={() => setShowResumeModal(false)}
                  className="rounded-xl border border-black/15 px-4 py-2 text-xs font-bold text-[#141318] transition hover:bg-neutral-100 dark:border-white/15 dark:text-slate-200 dark:hover:bg-white/5"
                >
                  Done
                </button>
              </div>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
