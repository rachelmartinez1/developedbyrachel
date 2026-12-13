
<template>
  <div class="tokyo_tm_about">
    <section class="skills-section">
        <div class="skills-heading">
        <span class="section-label">SKILLS</span>

        <h2>THE BUILDING <br/>BLOCKS.</h2>

        <p class="skills-intro">
            From intuitive interfaces to scalable infrastructure —
            engineering across the entire stack.
        </p>
        </div>

        <div class="carousel-controls">
        <span class="slide-counter">
            {{ String(activeIndex + 1).padStart(2, '0') }}
            /
            {{ String(skills.length).padStart(2, '0') }}
        </span>

        <div class="carousel-arrows">
            <button
            @click="moveCarousel(-1)"
            aria-label="Previous skill"
            :disabled="activeIndex === 0"
            >
            &#8592;
            </button>

            <button
            @click="moveCarousel(1)"
            aria-label="Next skill"
            :disabled="activeIndex === skills.length - 1"
            >
            &#8594;
            </button>
        </div>
        </div>

        <div
        class="skills-carousel"
        ref="carousel"
        @scroll.passive="updateActiveIndex"
        >
        <article
            v-for="(skill, index) in skills"
            :key="skill.title"
            class="skill-card"
        >
            <span class="card-number">
            {{ String(index + 1).padStart(2, '0') }}
            </span>

            <div class="skill-icon">{{ skill.icon }}</div>

            <h3>{{ skill.title }}</h3>

            <p>{{ skill.description }}</p>

            <div class="skill-technologies">
            <span
                v-for="technology in skill.technologies"
                :key="technology"
            >
                {{ technology }}
            </span>
            </div>
        </article>
        </div>

        <div class="carousel-pagination">
        <button
            v-for="(skill, index) in skills"
            :key="index"
            :class="{ active: activeIndex === index }"
            :aria-label="'Go to ' + skill.title"
            :aria-current="activeIndex === index ? 'true' : null"
            @click="goToSlide(index)"
        ></button>
        </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'Skills',

  data() {
    return {
      activeIndex: 0,

      skills: [
        {
          title: 'Frontend Engineering',
          icon: '</>',
          description:
            'Building responsive, intuitive and maintainable web applications with modern frontend technologies.',
          technologies: [
            'React', 'Vue', 'Angular',
            'TypeScript', 'JavaScript', 'HTML/CSS'
          ]
        },
        {
          title: 'Backend Engineering',
          icon: '{ }',
          description:
            'Developing scalable APIs, distributed services and reliable backend application logic.',
          technologies: [
            'Java', 'Python', 'Node.js',
            'Spring Boot', 'Flask'
          ]
        },
        {
          title: 'Cloud & Infrastructure',
          icon: '☁',
          description:
            'Designing cloud-native solutions and automating scalable infrastructure.',
          technologies: [
            'AWS', 'Terraform', 'Kubernetes',
            'ECS', 'RDS'
          ]
        },
        {
          title: 'DevOps & Automation',
          icon: '>_',
          description:
            'Streamlining software delivery through automated builds, testing and deployment workflows.',
          technologies: [
            'Docker', 'Jenkins', 'GitLab',
            'CI/CD', 'Linux', 'Git'
          ]
        },
        {
          title: 'Data & Integration',
          icon: '[ ]',
          description:
            'Connecting complex systems, optimizing databases and enabling real-time communication.',
          technologies: [
            'SQL', 'MySQL', 'REST APIs',
            'SSE', 'AWS RDS'
          ]
        },
        {
          title: 'System Architecture',
          icon: '◇',
          description:
            'Designing secure, scalable and maintainable software for complex enterprise environments.',
          technologies: [
            'Distributed Systems',
            'System Design',
            'Secure Development',
            'Systems Integration'
          ]
        }
      ]
    };
  },

  methods: {
    moveCarousel(direction) {
      this.goToSlide(this.activeIndex + direction);
    },

    goToSlide(index) {
      const target = Math.max(
        0,
        Math.min(index, this.skills.length - 1)
      );

      const carousel = this.$refs.carousel;
      const card = carousel.children[target];

      if (card) {
        carousel.scrollTo({
          left: card.offsetLeft - carousel.children[0].offsetLeft,
          behavior: window.matchMedia(
            '(prefers-reduced-motion: reduce)'
          ).matches ? 'auto' : 'smooth'
        });
      }
    },

    updateActiveIndex() {
      const carousel = this.$refs.carousel;
      const cards = Array.from(carousel.children);
      const origin = cards[0].offsetLeft;

      let closest = 0;
      let distance = Infinity;

      cards.forEach((card, index) => {
        const difference = Math.abs(
          card.offsetLeft - origin - carousel.scrollLeft
        );

        if (difference < distance) {
          distance = difference;
          closest = index;
        }
      });

      this.activeIndex = closest;
    }
  }
};
</script>

<style scoped>
.skills-section {
  width: 100%;
  max-width: 1100px;
  margin: 0 auto;
  box-sizing: border-box;
}

.section-label {
  display: inline-block;
  padding: 6px 12px;
  background: #e9e9e9;
  color: #222;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 2px;
}

.skills-heading h2 {
  margin: 24px 0 18px;
  font-size: clamp(32px, 4vw, 56px);
  font-weight: 800;
  line-height: 1.15;
  letter-spacing: -1.5px;
  color: #111;
}

.skills-intro {
  max-width: 540px;
  color: #777;
  font-size: 15px;
  line-height: 1.8;
  font-style: italic;
}

.carousel-controls {
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-top: 1px solid #ddd;
  margin-top: 30px;
  padding: 20px 0;
}

.slide-counter {
  font-size: 12px;
  letter-spacing: 2px;
  color: #777;
}

.carousel-arrows {
  display: flex;
  gap: 12px;
}

.carousel-arrows button {
  width: 44px;
  height: 44px;
  border: 1px solid #222;
  border-radius: 50%;
  background: transparent;
  color: #222;
  font-size: 22px;
  cursor: pointer;
  transition: all 0.25s ease;
}

.carousel-arrows button:hover:not(:disabled) {
  background: #171717;
  color: #fff;
}

.carousel-arrows button:disabled {
  opacity: 0.25;
  cursor: default;
}

.skills-carousel {
  --card-width: 300px;
  display: flex;
  position: relative;
  gap: 20px;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  scrollbar-width: none;
  padding: 16px 0 24px;
}

.skills-carousel::-webkit-scrollbar {
  display: none;
}

/* Allow the final card to snap to the start. */
.skills-carousel::after {
  content: '';
  flex: 0 0 max(0px, calc(100% - var(--card-width) - 20px));
}

.skill-card {
  position: relative;
  flex: 0 0 var(--card-width);
  min-height: 340px;
  box-sizing: border-box;
  padding: 28px;
  background: #171717;
  border: 1px solid #292929;
  border-radius: 18px;
  color: #fff;
  scroll-snap-align: start;
  display: flex;
  flex-direction: column;
  transition:
    transform 0.35s ease,
    background 0.35s ease,
    box-shadow 0.35s ease,
    border-color 0.35s ease;
}

.skill-card:hover {
  transform: translateY(-8px) rotate(-1.5deg);
  background: #24202c;
  border-color: #9271cf;
  box-shadow: 0 12px 28px rgba(130, 90, 200, 0.15);
}

.card-number {
  position: absolute;
  top: 24px;
  right: 24px;
  color: #999;
  font-size: 12px;
  letter-spacing: 2px;
}

.skill-icon {
  color: #c3a6ff;
  font-size: 42px;
  font-weight: 600;
  font-family: monospace;
  margin-bottom: 24px;
}

.skill-card h3 {
  color: #fff;
  font-size: 22px;
  font-weight: 700;
  line-height: 1.3;
  margin: 0 0 14px;
}

.skill-card p {
  color: #bcbcbc;
  font-size: 14px;
  line-height: 1.7;
  margin-bottom: 24px;
}

.skill-technologies {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  border-top: 1px solid #383838;
  padding-top: 20px;
  margin-top: auto;
}

.skill-technologies span {
  font-size: 11px;
  padding: 5px 9px;
  color: #ddd;
  border: 1px solid #444;
  border-radius: 4px;
}

.carousel-pagination {
  display: flex;
  justify-content: center;
  gap: 8px;
  margin-top: 12px;
}

.carousel-pagination button {
  width: 8px;
  height: 8px;
  padding: 0;
  border: none;
  border-radius: 8px;
  background: #ccc;
  cursor: pointer;
  transition: all 0.3s ease;
}

.carousel-pagination button.active {
  width: 28px;
  background: #171717;
}

button:focus-visible {
  outline: 2px solid #9271cf;
  outline-offset: 4px;
}

@media (max-width: 600px) {
  .skills-section {
    padding: 40px 20px;
  }

  .skills-carousel {
    --card-width: 85%;
  }

  .skill-card {
    min-height: 320px;
  }

  .skills-heading h2 {
    font-size: 34px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .skill-card,
  .carousel-arrows button,
  .carousel-pagination button {
    transition: none;
  }

  .skill-card:hover {
    transform: none;
  }
}
</style>
