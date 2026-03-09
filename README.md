export default function PortfolioCloneStyle() {
  const services = [
    "Brand Identity",
    "Social Media Design",
    "Brochure Design",
    "Poster Design",
    "Logo Design",
    "Photo Editing",
  ];

  const projects = [
    {
      title: "Luxury Apartment Campaign",
      category: "Real Estate Design",
      desc: "Premium brochure and social media creatives for a residential apartment launch.",
    },
    {
      title: "Modern Brand Kit",
      category: "Brand Identity",
      desc: "Logo, typography, color palette, and identity system for a modern business.",
    },
    {
      title: "Instagram Ad Creatives",
      category: "Social Media",
      desc: "High-converting carousel posts, story creatives, and promotional visuals.",
    },
  ];

  return (
    <div className="min-h-screen bg-[#06070a] text-white selection:bg-white selection:text-black">
      <div className="fixed inset-0 -z-10 overflow-hidden">
        <div className="absolute left-[-10%] top-[-10%] h-72 w-72 rounded-full bg-cyan-500/15 blur-3xl" />
        <div className="absolute right-[-5%] top-[20%] h-80 w-80 rounded-full bg-blue-500/15 blur-3xl" />
        <div className="absolute bottom-[-10%] left-[25%] h-96 w-96 rounded-full bg-indigo-500/10 blur-3xl" />
        <div className="absolute inset-0 bg-[radial-gradient(circle_at_center,rgba(255,255,255,0.05),transparent_45%)]" />
      </div>

      <header className="sticky top-0 z-50 border-b border-white/10 bg-black/30 backdrop-blur-xl">
        <div className="mx-auto flex max-w-6xl items-center justify-between px-6 py-4">
          <a href="#home" className="text-lg font-semibold tracking-wide text-white/90">
            Arun<span className="text-cyan-400">.</span>
          </a>
          <nav className="hidden gap-8 text-sm text-white/70 md:flex">
            <a href="#about" className="transition hover:text-white">About</a>
            <a href="#services" className="transition hover:text-white">Services</a>
            <a href="#projects" className="transition hover:text-white">Projects</a>
            <a href="#contact" className="transition hover:text-white">Contact</a>
          </nav>
        </div>
      </header>

      <main>
        <section id="home" className="mx-auto flex min-h-[92vh] max-w-6xl items-center px-6 py-20">
          <div className="max-w-4xl">
            <p className="mb-4 text-sm uppercase tracking-[0.35em] text-cyan-300/80">
              Graphic Designer Portfolio
            </p>
            <h1 className="text-5xl font-semibold leading-tight tracking-tight sm:text-6xl md:text-7xl">
              I design bold,
              <br />
              premium visuals that
              <br />
              <span className="bg-gradient-to-r from-cyan-300 via-blue-400 to-indigo-400 bg-clip-text text-transparent">
                make brands stand out.
              </span>
            </h1>
            <p className="mt-6 max-w-2xl text-base leading-8 text-white/65 sm:text-lg">
              I’m Arun, a creative graphic designer focused on social media creatives, branding,
              brochures, and high-quality visual storytelling for modern businesses.
            </p>
            <div className="mt-10 flex flex-wrap gap-4">
              <a
                href="#projects"
                className="rounded-full border border-cyan-300/30 bg-white px-6 py-3 text-sm font-medium text-black transition hover:scale-[1.02]"
              >
                View Projects
              </a>
              <a
                href="#contact"
                className="rounded-full border border-white/15 bg-white/5 px-6 py-3 text-sm font-medium text-white transition hover:bg-white/10"
              >
                Let’s Work Together
              </a>
            </div>
          </div>
        </section>

        <section id="about" className="mx-auto max-w-6xl px-6 py-20">
          <div className="grid gap-10 md:grid-cols-2">
            <div>
              <p className="mb-3 text-sm uppercase tracking-[0.25em] text-cyan-300/80">About</p>
              <h2 className="text-3xl font-semibold tracking-tight sm:text-4xl">
                Clean, strategic, and visually powerful design.
              </h2>
            </div>
            <div className="rounded-3xl border border-white/10 bg-white/5 p-8 text-white/70 shadow-2xl shadow-black/30 backdrop-blur-xl">
              <p className="leading-8">
                I create premium design solutions that help brands present themselves with clarity,
                confidence, and style. From real estate promotions to social media campaigns and
                branding assets, I focus on visuals that are modern, effective, and memorable.
              </p>
            </div>
          </div>
        </section>

        <section id="services" className="mx-auto max-w-6xl px-6 py-20">
          <div className="mb-10 flex items-end justify-between gap-6">
            <div>
              <p className="mb-3 text-sm uppercase tracking-[0.25em] text-cyan-300/80">Services</p>
              <h2 className="text-3xl font-semibold tracking-tight sm:text-4xl">What I do</h2>
            </div>
          </div>
          <div className="grid gap-5 sm:grid-cols-2 lg:grid-cols-3">
            {services.map((service) => (
              <div
                key={service}
                className="group rounded-3xl border border-white/10 bg-white/[0.04] p-6 transition duration-300 hover:-translate-y-1 hover:border-cyan-300/30 hover:bg-white/[0.06]"
              >
                <div className="mb-4 h-11 w-11 rounded-2xl bg-gradient-to-br from-cyan-300/20 to-blue-500/20 ring-1 ring-white/10" />
                <h3 className="text-lg font-medium text-white">{service}</h3>
                <p className="mt-2 text-sm leading-7 text-white/55">
                  High-quality creative execution with a premium and modern visual direction.
                </p>
              </div>
            ))}
          </div>
        </section>

        <section id="projects" className="mx-auto max-w-6xl px-6 py-20">
          <div className="mb-10">
            <p className="mb-3 text-sm uppercase tracking-[0.25em] text-cyan-300/80">Projects</p>
            <h2 className="text-3xl font-semibold tracking-tight sm:text-4xl">Selected work</h2>
          </div>
          <div className="space-y-6">
            {projects.map((project, index) => (
              <div
                key={project.title}
                className="grid gap-6 rounded-[2rem] border border-white/10 bg-white/[0.04] p-5 transition duration-300 hover:border-cyan-300/30 hover:bg-white/[0.06] md:grid-cols-[1.2fr_1fr] md:p-6"
              >
                <div className="min-h-[220px] rounded-[1.5rem] bg-gradient-to-br from-white/10 to-white/5 ring-1 ring-white/10" />
                <div className="flex flex-col justify-center">
                  <span className="mb-3 text-sm text-cyan-300/80">0{index + 1}</span>
                  <h3 className="text-2xl font-semibold">{project.title}</h3>
                  <p className="mt-2 text-sm uppercase tracking-[0.25em] text-white/45">{project.category}</p>
                  <p className="mt-5 max-w-lg text-sm leading-7 text-white/60">{project.desc}</p>
                  <div className="mt-6 flex gap-3">
                    <button className="rounded-full border border-white/10 bg-white/5 px-4 py-2 text-sm text-white/85">
                      Preview
                    </button>
                    <button className="rounded-full border border-cyan-300/25 bg-cyan-300/10 px-4 py-2 text-sm text-cyan-200">
                      Case Study
                    </button>
                  </div>
                </div>
              </div>
            ))}
          </div>
        </section>

        <section id="contact" className="mx-auto max-w-6xl px-6 py-24">
          <div className="rounded-[2rem] border border-white/10 bg-white/[0.05] p-8 text-center backdrop-blur-xl sm:p-12">
            <p className="mb-3 text-sm uppercase tracking-[0.25em] text-cyan-300/80">Contact</p>
            <h2 className="text-3xl font-semibold tracking-tight sm:text-4xl">
              Let’s build something visually exceptional.
            </h2>
            <p className="mx-auto mt-4 max-w-2xl text-sm leading-7 text-white/60 sm:text-base">
              Available for freelance projects, brand visuals, social media design, brochures, and
              creative collaborations.
            </p>
            <div className="mt-8 flex flex-wrap items-center justify-center gap-4">
              <a href="mailto:yourmail@example.com" className="rounded-full bg-white px-6 py-3 text-sm font-medium text-black">
                yourmail@example.com
              </a>
              <a href="https://instagram.com" className="rounded-full border border-white/10 bg-white/5 px-6 py-3 text-sm font-medium text-white">
                Instagram
              </a>
            </div>
          </div>
        </section>
      </main>
    </div>
  );
}
