import React, { useMemo, useState } from "react";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Badge } from "@/components/ui/badge";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import {
  Fish,
  Waves,
  Leaf,
  Users,
  MapPin,
  Calendar,
  HeartHandshake,
  HandHeart,
  Sparkles,
  ShieldCheck,
  Recycle,
  ArrowRight,
  Instagram,
  Mail,
  Phone,
  ExternalLink,
} from "lucide-react";
import { motion } from "framer-motion";

/**
 * Fishburgh Outdoors — Hip landing page
 * - Single-file React component
 * - Tailwind styling
 * - Swap placeholder links + stats with real data
 */

const FADE_UP = {
  initial: { opacity: 0, y: 14 },
  whileInView: { opacity: 1, y: 0 },
  viewport: { once: true, amount: 0.2 },
  transition: { duration: 0.5, ease: "easeOut" },
};

function Pill({ icon: Icon, children }: { icon: any; children: React.ReactNode }) {
  return (
    <div className="inline-flex items-center gap-2 rounded-full border bg-background/60 px-3 py-1 text-sm shadow-sm backdrop-blur">
      <Icon className="h-4 w-4" />
      <span className="text-foreground/90">{children}</span>
    </div>
  );
}

function SectionTitle({
  eyebrow,
  title,
  desc,
}: {
  eyebrow: string;
  title: string;
  desc?: string;
}) {
  return (
    <div className="max-w-2xl">
      <div className="mb-2 inline-flex items-center gap-2">
        <Badge variant="secondary" className="rounded-full">
          {eyebrow}
        </Badge>
      </div>
      <h2 className="text-3xl font-semibold tracking-tight sm:text-4xl">{title}</h2>
      {desc ? <p className="mt-3 text-base text-muted-foreground">{desc}</p> : null}
    </div>
  );
}

export default function FishburghOutdoorsLanding() {
  const [query, setQuery] = useState("");

  const programs = useMemo(
    () => [
      {
        title: "Urban Youth Fishing Clinics",
        icon: Fish,
        blurb:
          "Hands-on instruction, gear access, and confidence-building for kids who don’t always have easy river access.",
        bullets: ["Beginner-friendly", "All ages welcome", "Safety-first"],
      },
      {
        title: "River Stewardship Days",
        icon: Leaf,
        blurb:
          "Clean-ups, habitat care, and citizen science that turn ‘I love the river’ into ‘I protect the river.’",
        bullets: ["Litter removal", "Shoreline care", "Data + learning"],
      },
      {
        title: "Community Events + Pop-Ups",
        icon: Users,
        blurb:
          "Neighborhood meetups that mix culture, outdoor joy, and practical skills.",
        bullets: ["Family-friendly", "Local partners", "Good vibes"],
      },
    ],
    []
  );

  const impact = useMemo(
    () => [
      { label: "Youth reached", value: "300+", icon: Sparkles },
      { label: "Events hosted", value: "25+", icon: Calendar },
      { label: "Bags of trash removed", value: "120+", icon: Recycle },
      { label: "Neighborhood partners", value: "15+", icon: HeartHandshake },
    ],
    []
  );

  const filteredFaq = useMemo(() => {
    const faq = [
      {
        q: "Do we need our own fishing gear?",
        a: "Nope. We often provide loaner gear and basic tackle. If you have your own, bring it.",
      },
      {
        q: "Is this only for kids?",
        a: "Youth are the center, but families and community members are welcome at many events.",
      },
      {
        q: "Where do events happen?",
        a: "Around Pittsburgh waterways and neighborhood spots. Exact locations are shared per event.",
      },
      {
        q: "How can I help?",
        a: "Volunteer, donate, sponsor a clinic, or connect us to a school or community org.",
      },
    ];
    const t = query.trim().toLowerCase();
    if (!t) return faq;
    return faq.filter((x) => (x.q + " " + x.a).toLowerCase().includes(t));
  }, [query]);

  return (
    <div className="min-h-screen bg-gradient-to-b from-background via-background to-background">
      {/* Top glow */}
      <div className="pointer-events-none fixed inset-x-0 -top-40 h-96 bg-gradient-to-b from-foreground/10 to-transparent blur-3xl" />

      {/* Nav */}
      <header className="sticky top-0 z-40 border-b bg-background/70 backdrop-blur">
        <div className="mx-auto flex max-w-6xl items-center justify-between px-4 py-3 sm:px-6">
          <div className="flex items-center gap-3">
            <div className="grid h-10 w-10 place-items-center rounded-2xl border bg-foreground text-background shadow-sm">
              <Waves className="h-5 w-5" />
            </div>
            <div className="leading-tight">
              <div className="font-semibold tracking-tight">Fishburgh Outdoors</div>
              <div className="text-xs text-muted-foreground">Pittsburgh • Fishing • Stewardship</div>
            </div>
          </div>

          <nav className="hidden items-center gap-6 text-sm text-muted-foreground md:flex">
            <a className="hover:text-foreground" href="#programs">
              Programs
            </a>
            <a className="hover:text-foreground" href="#impact">
              Impact
            </a>
            <a className="hover:text-foreground" href="#events">
              Events
            </a>
            <a className="hover:text-foreground" href="#faq">
              FAQ
            </a>
            <a className="hover:text-foreground" href="#contact">
              Contact
            </a>
          </nav>

          <div className="flex items-center gap-2">
            <Button variant="ghost" className="hidden sm:inline-flex" asChild>
              <a href="#volunteer">
                Volunteer <ArrowRight className="ml-2 h-4 w-4" />
              </a>
            </Button>
            <Button className="rounded-2xl" asChild>
              <a href="#donate">
                Donate <HandHeart className="ml-2 h-4 w-4" />
              </a>
            </Button>
          </div>
        </div>
      </header>

      {/* Hero */}
      <main>
        <section className="relative">
          <div className="mx-auto max-w-6xl px-4 py-14 sm:px-6 sm:py-20">
            <div className="grid items-center gap-10 lg:grid-cols-12">
              <motion.div {...FADE_UP} className="lg:col-span-7">
                <div className="flex flex-wrap gap-2">
                  <Pill icon={MapPin}>Pittsburgh-born, river-forward</Pill>
                  <Pill icon={ShieldCheck}>Youth-centered + safety-first</Pill>
                  <Pill icon={Leaf}>Environmental stewardship</Pill>
                </div>

                <h1 className="mt-6 text-4xl font-semibold tracking-tight sm:text-5xl">
                  Help Pittsburgh’s kids find the river, then care for it.
                </h1>
                <p className="mt-4 max-w-2xl text-lg text-muted-foreground">
                  Fishburgh Outdoors is an urban youth-centric nonprofit that blends fishing skills,
                  neighborhood community, and hands-on environmental stewardship.
                </p>

                <div className="mt-8 flex flex-col gap-3 sm:flex-row">
                  <Button size="lg" className="rounded-2xl" asChild>
                    <a href="#events">
                      See upcoming events <Calendar className="ml-2 h-5 w-5" />
                    </a>
                  </Button>
                  <Button size="lg" variant="secondary" className="rounded-2xl" asChild>
                    <a href="#programs">
                      Explore programs <ArrowRight className="ml-2 h-5 w-5" />
                    </a>
                  </Button>
                </div>

                <div className="mt-6 flex flex-wrap gap-3 text-sm text-muted-foreground">
                  <span className="inline-flex items-center gap-2">
                    <HeartHandshake className="h-4 w-4" /> Partner with schools + community orgs
                  </span>
                  <span className="inline-flex items-center gap-2">
                    <Recycle className="h-4 w-4" /> Clean water, clean banks, clean habits
                  </span>
                </div>
              </motion.div>

              <motion.div {...FADE_UP} className="lg:col-span-5">
                <Card className="rounded-3xl shadow-sm">
                  <CardHeader>
                    <CardTitle className="text-xl">Quick ways to plug in</CardTitle>
                  </CardHeader>
                  <CardContent className="space-y-4">
                    <div className="rounded-2xl border bg-muted/40 p-4">
                      <div className="flex items-start gap-3">
                        <div className="grid h-10 w-10 place-items-center rounded-2xl bg-background shadow-sm">
                          <Users className="h-5 w-5" />
                        </div>
                        <div>
                          <div className="font-medium">Volunteer</div>
                          <div className="text-sm text-muted-foreground">
                            Mentors, event help, photographers, shoreline crews.
                          </div>
                        </div>
                      </div>
                      <div className="mt-3">
                        <Button variant="secondary" className="w-full rounded-2xl" asChild>
                          <a href="#volunteer">Join the crew</a>
                        </Button>
                      </div>
                    </div>

                    <div className="rounded-2xl border bg-muted/40 p-4">
                      <div className="flex items-start gap-3">
                        <div className="grid h-10 w-10 place-items-center rounded-2xl bg-background shadow-sm">
                          <HandHeart className="h-5 w-5" />
                        </div>
                        <div>
                          <div className="font-medium">Donate</div>
                          <div className="text-sm text-muted-foreground">
                            Gear, transportation, snacks, and program supplies.
                          </div>
                        </div>
                      </div>
                      <div className="mt-3">
                        <Button className="w-full rounded-2xl" asChild>
                          <a href="#donate">Support a clinic</a>
                        </Button>
                      </div>
                    </div>

                    <div className="rounded-2xl border bg-muted/40 p-4">
                      <div className="flex items-start gap-3">
                        <div className="grid h-10 w-10 place-items-center rounded-2xl bg-background shadow-sm">
                          <Leaf className="h-5 w-5" />
                        </div>
                        <div>
                          <div className="font-medium">Sponsor</div>
                          <div className="text-sm text-muted-foreground">
                            Businesses can fund events, gear kits, and stewardship days.
                          </div>
                        </div>
                      </div>
                      <div className="mt-3">
                        <Button variant="outline" className="w-full rounded-2xl" asChild>
                          <a href="#contact">
                            Become a sponsor <ExternalLink className="ml-2 h-4 w-4" />
                          </a>
                        </Button>
                      </div>
                    </div>
                  </CardContent>
                </Card>
              </motion.div>
            </div>
          </div>
        </section>

        {/* Programs */}
        <section id="programs" className="mx-auto max-w-6xl px-4 py-14 sm:px-6">
          <motion.div {...FADE_UP}>
            <SectionTitle
              eyebrow="What we do"
              title="Programs built for the city, powered by the water"
              desc="We teach fishing as a gateway to confidence, community, and environmental responsibility."
            />
          </motion.div>

          <div className="mt-8 grid gap-5 md:grid-cols-3">
            {programs.map((p) => (
              <motion.div key={p.title} {...FADE_UP}>
                <Card className="h-full rounded-3xl shadow-sm">
                  <CardHeader>
                    <div className="flex items-center gap-3">
                      <div className="grid h-11 w-11 place-items-center rounded-2xl border bg-muted/40">
                        <p.icon className="h-5 w-5" />
                      </div>
                      <CardTitle className="text-xl">{p.title}</CardTitle>
                    </div>
                  </CardHeader>
                  <CardContent>
                    <p className="text-muted-foreground">{p.blurb}</p>
                    <div className="mt-4 flex flex-wrap gap-2">
                      {p.bullets.map((b) => (
                        <Badge key={b} variant="secondary" className="rounded-full">
                          {b}
                        </Badge>
                      ))}
                    </div>
                  </CardContent>
                </Card>
              </motion.div>
            ))}
          </div>
        </section>

        {/* Impact */}
        <section
          id="impact"
          className="mx-auto max-w-6xl px-4 py-14 sm:px-6"
        >
          <motion.div {...FADE_UP}>
            <SectionTitle
              eyebrow="Impact"
              title="Small actions, big ripples"
              desc="Swap these placeholder numbers with your real stats when ready."
            />
          </motion.div>

          <div className="mt-8 grid gap-5 sm:grid-cols-2 lg:grid-cols-4">
            {impact.map((i) => (
              <motion.div key={i.label} {...FADE_UP}>
                <Card className="rounded-3xl shadow-sm">
                  <CardContent className="p-6">
                    <div className="flex items-center justify-between">
                      <div>
                        <div className="text-3xl font-semibold tracking-tight">{i.value}</div>
                        <div className="mt-1 text-sm text-muted-foreground">{i.label}</div>
                      </div>
                      <div className="grid h-12 w-12 place-items-center rounded-2xl border bg-muted/40">
                        <i.icon className="h-5 w-5" />
                      </div>
                    </div>
                  </CardContent>
                </Card>
              </motion.div>
            ))}
          </div>

          <motion.div {...FADE_UP} className="mt-8">
            <Card className="rounded-3xl shadow-sm">
              <CardContent className="grid gap-6 p-6 md:grid-cols-2 md:items-center">
                <div>
                  <div className="text-xl font-semibold tracking-tight">
                    Our vibe: joyful outdoors, serious stewardship.
                  </div>
                  <p className="mt-2 text-muted-foreground">
                    We meet youth where they are: city neighborhoods, school communities, and
                    local waterways. Then we build skills and a sense of ownership over the river.
                  </p>
                </div>
                <div className="grid gap-3">
                  <div className="flex items-start gap-3 rounded-2xl border bg-muted/40 p-4">
                    <Sparkles className="mt-0.5 h-5 w-5" />
                    <div>
                      <div className="font-medium">Skills that stick</div>
                      <div className="text-sm text-muted-foreground">
                        Knots, casting, species ID, safe handling.
                      </div>
                    </div>
                  </div>
                  <div className="flex items-start gap-3 rounded-2xl border bg-muted/40 p-4">
                    <Leaf className="mt-0.5 h-5 w-5" />
                    <div>
                      <div className="font-medium">Care for habitat</div>
                      <div className="text-sm text-muted-foreground">
                        Leave-no-trace, cleanups, waterway respect.
                      </div>
                    </div>
                  </div>
                </div>
              </CardContent>
            </Card>
          </motion.div>
        </section>

        {/* Events */}
        <section id="events" className="mx-auto max-w-6xl px-4 py-14 sm:px-6">
          <motion.div {...FADE_UP}>
            <SectionTitle
              eyebrow="Get outside"
              title="Upcoming events"
              desc="Hook this up to your real calendar later. For now, these are stylish placeholders."
            />
          </motion.div>

          <div className="mt-8 grid gap-5 md:grid-cols-3">
            {[1, 2, 3].map((n) => (
              <motion.div key={n} {...FADE_UP}>
                <Card className="rounded-3xl shadow-sm">
                  <CardContent className="p-6">
                    <div className="flex items-start justify-between gap-4">
                      <div>
                        <div className="text-sm text-muted-foreground">Spring / Summer</div>
                        <div className="mt-1 text-lg font-semibold tracking-tight">
                          Community Fishing Clinic #{n}
                        </div>
                      </div>
                      <Badge className="rounded-full" variant="secondary">
                        Free
                      </Badge>
                    </div>
                    <div className="mt-4 space-y-2 text-sm text-muted-foreground">
                      <div className="flex items-center gap-2">
                        <Calendar className="h-4 w-4" /> Date TBA
                      </div>
                      <div className="flex items-center gap-2">
                        <MapPin className="h-4 w-4" /> Pittsburgh waterway
                      </div>
                      <div className="flex items-center gap-2">
                        <Waves className="h-4 w-4" /> Beginner-friendly
                      </div>
                    </div>
                    <div className="mt-5">
                      <Button variant="outline" className="w-full rounded-2xl" asChild>
                        <a href="#contact">
                          Get event updates <ArrowRight className="ml-2 h-4 w-4" />
                        </a>
                      </Button>
                    </div>
                  </CardContent>
                </Card>
              </motion.div>
            ))}
          </div>
        </section>

        {/* Volunteer + Donate */}
        <section className="mx-auto max-w-6xl px-4 py-14 sm:px-6">
          <div className="grid gap-5 lg:grid-cols-2">
            <motion.div {...FADE_UP} id="volunteer">
              <Card className="h-full rounded-3xl shadow-sm">
                <CardHeader>
                  <CardTitle className="text-2xl">Volunteer with Fishburgh</CardTitle>
                </CardHeader>
                <CardContent className="space-y-4">
                  <p className="text-muted-foreground">
                    Whether you’re a seasoned angler or a first-time helper, we’ll plug you into the
                    right role.
                  </p>
                  <div className="grid gap-3">
                    {["Clinic helpers", "Stewardship crews", "Photography / media", "Mentors"].map(
                      (x) => (
                        <div
                          key={x}
                          className="flex items-center justify-between rounded-2xl border bg-muted/40 p-4"
                        >
                          <span className="font-medium">{x}</span>
                          <Users className="h-5 w-5 text-muted-foreground" />
                        </div>
                      )
                    )}
                  </div>
                  <Button className="w-full rounded-2xl" asChild>
                    <a href="#contact">I want to volunteer</a>
                  </Button>
                </CardContent>
              </Card>
            </motion.div>

            <motion.div {...FADE_UP} id="donate">
              <Card className="h-full rounded-3xl shadow-sm">
                <CardHeader>
                  <CardTitle className="text-2xl">Donate, sponsor, or supply</CardTitle>
                </CardHeader>
                <CardContent className="space-y-4">
                  <p className="text-muted-foreground">
                    Your support helps cover youth gear kits, transportation, permits, snacks, and
                    stewardship supplies.
                  </p>
                  <div className="grid gap-3 sm:grid-cols-3">
                    {["$25", "$50", "$100"].map((amt) => (
                      <div key={amt} className="rounded-2xl border bg-muted/40 p-4 text-center">
                        <div className="text-2xl font-semibold">{amt}</div>
                        <div className="mt-1 text-xs text-muted-foreground">Suggested</div>
                      </div>
                    ))}
                  </div>
                  <div className="flex flex-col gap-3 sm:flex-row">
                    <Button className="rounded-2xl" asChild>
                      <a href="#contact">
                        Donate now <HandHeart className="ml-2 h-4 w-4" />
                      </a>
                    </Button>
                    <Button variant="secondary" className="rounded-2xl" asChild>
                      <a href="#contact">
                        Sponsor an event <HeartHandshake className="ml-2 h-4 w-4" />
                      </a>
                    </Button>
                  </div>
                  <div className="text-sm text-muted-foreground">
                    Prefer in-kind donations (rods, life vests, tackle, gloves, trash bags)?
                    <span className="ml-1 font-medium text-foreground">We love that.</span>
                  </div>
                </CardContent>
              </Card>
            </motion.div>
          </div>
        </section>

        {/* FAQ */}
        <section id="faq" className="mx-auto max-w-6xl px-4 py-14 sm:px-6">
          <motion.div {...FADE_UP}>
            <SectionTitle
              eyebrow="FAQ"
              title="Questions? Cast them here"
              desc="Type to filter. Quick answers now, deeper convos anytime."
            />
          </motion.div>

          <motion.div {...FADE_UP} className="mt-6 max-w-xl">
            <div className="flex items-center gap-2 rounded-2xl border bg-background/60 p-2 shadow-sm backdrop-blur">
              <Input
                value={query}
                onChange={(e) => setQuery(e.target.value)}
                placeholder="Search questions…"
                className="border-0 bg-transparent focus-visible:ring-0"
              />
              <Button variant="secondary" className="rounded-2xl" onClick={() => setQuery("")}
              >
                Clear
              </Button>
            </div>
          </motion.div>

          <div className="mt-8 grid gap-5 md:grid-cols-2">
            {filteredFaq.map((f) => (
              <motion.div key={f.q} {...FADE_UP}>
                <Card className="rounded-3xl shadow-sm">
                  <CardContent className="p-6">
                    <div className="text-lg font-semibold tracking-tight">{f.q}</div>
                    <p className="mt-2 text-muted-foreground">{f.a}</p>
                  </CardContent>
                </Card>
              </motion.div>
            ))}
          </div>
        </section>

        {/* Contact */}
        <section id="contact" className="mx-auto max-w-6xl px-4 py-14 sm:px-6">
          <motion.div {...FADE_UP}>
            <SectionTitle
              eyebrow="Connect"
              title="Let’s build something good for the water"
              desc="Drop a note. We’ll follow up about volunteering, partnerships, sponsorships, or upcoming events."
            />
          </motion.div>

          <div className="mt-8 grid gap-5 lg:grid-cols-12">
            <motion.div {...FADE_UP} className="lg:col-span-7">
              <Card className="rounded-3xl shadow-sm">
                <CardContent className="space-y-4 p-6">
                  <div className="grid gap-3 sm:grid-cols-2">
                    <Input placeholder="Name" />
                    <Input placeholder="Email" type="email" />
                  </div>
                  <Input placeholder="Subject (Volunteer, Donate, Partner, Media…)" />
                  <Textarea placeholder="Message" className="min-h-[120px]" />
                  <Button className="w-full rounded-2xl">
                    Send message <ArrowRight className="ml-2 h-4 w-4" />
                  </Button>
                  <div className="text-xs text-muted-foreground">
                    This form is a frontend placeholder. Wire it to your email service or form backend.
                  </div>
                </CardContent>
              </Card>
            </motion.div>

            <motion.div {...FADE_UP} className="lg:col-span-5">
              <Card className="rounded-3xl shadow-sm">
                <CardContent className="space-y-4 p-6">
                  <div className="rounded-2xl border bg-muted/40 p-4">
                    <div className="text-sm text-muted-foreground">Email</div>
                    <div className="mt-1 flex items-center gap-2 font-medium">
                      <Mail className="h-4 w-4" /> hello@fishburghoutdoors.org
                    </div>
                  </div>
                  <div className="rounded-2xl border bg-muted/40 p-4">
                    <div className="text-sm text-muted-foreground">Phone</div>
                    <div className="mt-1 flex items-center gap-2 font-medium">
                      <Phone className="h-4 w-4" /> (412) 555-0123
                    </div>
                  </div>
                  <div className="rounded-2xl border bg-muted/40 p-4">
                    <div className="text-sm text-muted-foreground">Instagram</div>
                    <div className="mt-1 flex items-center gap-2 font-medium">
                      <Instagram className="h-4 w-4" /> @fishburghoutdoors
                    </div>
                  </div>

                  <div className="rounded-2xl border bg-muted/40 p-4">
                    <div className="flex items-start gap-3">
                      <div className="grid h-10 w-10 place-items-center rounded-2xl bg-background shadow-sm">
                        <Waves className="h-5 w-5" />
                      </div>
                      <div>
                        <div className="font-medium">Newsletter</div>
                        <div className="text-sm text-muted-foreground">
                          One email a month. Events, wins, and ways to help.
                        </div>
                        <div className="mt-3 flex gap-2">
                          <Input placeholder="you@email.com" type="email" />
                          <Button className="rounded-2xl" variant="secondary">
                            Join
                          </Button>
                        </div>
                      </div>
                    </div>
                  </div>
                </CardContent>
              </Card>
            </motion.div>
          </div>
        </section>

        {/* Footer */}
        <footer className="border-t">
          <div className="mx-auto grid max-w-6xl gap-8 px-4 py-10 sm:px-6 md:grid-cols-3">
            <div>
              <div className="flex items-center gap-3">
                <div className="grid h-10 w-10 place-items-center rounded-2xl border bg-foreground text-background shadow-sm">
                  <Waves className="h-5 w-5" />
                </div>
                <div className="font-semibold tracking-tight">Fishburgh Outdoors</div>
              </div>
              <p className="mt-3 text-sm text-muted-foreground">
                An urban youth-centric Pittsburgh nonprofit using fishing and stewardship to build
                skills, community, and healthier waterways.
              </p>
            </div>

            <div className="text-sm">
              <div className="font-semibold">Links</div>
              <div className="mt-3 grid gap-2 text-muted-foreground">
                <a className="hover:text-foreground" href="#programs">
                  Programs
                </a>
                <a className="hover:text-foreground" href="#events">
                  Events
                </a>
                <a className="hover:text-foreground" href="#donate">
                  Donate
                </a>
                <a className="hover:text-foreground" href="#volunteer">
                  Volunteer
                </a>
              </div>
            </div>

            <div className="text-sm">
              <div className="font-semibold">Legal</div>
              <div className="mt-3 grid gap-2 text-muted-foreground">
                <span>© {new Date().getFullYear()} Fishburgh Outdoors</span>
                <span className="inline-flex items-center gap-2">
                  <ShieldCheck className="h-4 w-4" /> Safety and inclusivity are non-negotiable
                </span>
                <span className="inline-flex items-center gap-2">
                  <Leaf className="h-4 w-4" /> Leave it better than you found it
                </span>
              </div>
            </div>
          </div>

          <div className="border-t">
            <div className="mx-auto flex max-w-6xl flex-col gap-3 px-4 py-6 text-xs text-muted-foreground sm:flex-row sm:items-center sm:justify-between sm:px-6">
              <div className="inline-flex items-center gap-2">
                <Sparkles className="h-4 w-4" /> Built for bold community + clean water
              </div>
              <div className="inline-flex items-center gap-3">
                <a className="hover:text-foreground" href="#contact">
                  Contact
                </a>
                <span aria-hidden>•</span>
                <a className="hover:text-foreground" href="#donate">
                  Donate
                </a>
                <span aria-hidden>•</span>
                <a className="hover:text-foreground" href="#volunteer">
                  Volunteer
                </a>
              </div>
            </div>
          </div>
        </footer>
      </main>
    </div>
  );
}
