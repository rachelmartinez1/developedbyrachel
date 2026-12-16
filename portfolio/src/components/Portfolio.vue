<template>
  <div class="tokyo_tm_portfolio">
    <div class="tokyo_tm_title">
      <div class="title_flex">
        <section class="engineering-experience"> 
          <div class="engineering-header">
            <span class="section-label">SELECTED WORK</span>

            <h1>ENGINEERING IN PRACTICE.</h1>

            <p>
              A closer look at my technical experience,
              engineering capabilities, and approach to
              building reliable software.
            </p>
          </div>

          <!-- Professional Statistics -->
          <div class="engineering-stats">
            <div
              v-for="stat in engineeringStats"
              :key="stat.label"
              class="engineering-stat"
            >
              <h2>{{ stat.value }}</h2>
              <p>{{ stat.label }}</p>
            </div>
          </div>

          <!-- Engineering Experience -->
          <div class="engineering-section">
            <h3 class="engineering-section-title">
              ENGINEERING EXPERIENCE
            </h3>

            <div class="engineering-grid">
              <article
                v-for="(item, index) in experiences"
                :key="item.title"
                class="engineering-card"
              >
                <div class="engineering-card-header">
                  <span class="engineering-symbol">
                    {{ item.symbol }}
                  </span>

                  <span class="engineering-number">
                    {{ String(index + 1).padStart(2, '0') }}
                  </span>
                </div>

                <h2>{{ item.title }}</h2>

                <p>{{ item.description }}</p>

                <div class="technology-tags">
                  <span
                    v-for="technology in item.technologies"
                    :key="technology"
                  >
                    {{ technology }}
                  </span>
                </div>
              </article>
            </div>
          </div>

          <!-- Featured Implementation -->
          <div class="engineering-section">
            <h3 class="engineering-section-title">
              FEATURED IMPLEMENTATION
            </h3>

            <article class="featured-implementation">

              <span class="featured-label">
                DESIGN · DEVELOPMENT · DEPLOYMENT
              </span>

              <h2>Developed by Rachel.</h2>

              <p>
                A personal engineering portfolio designed,
                developed, and deployed using Vue.js and
                AWS infrastructure.
              </p>

              <div class="architecture-flow">
                <div class="architecture-node">
                  <small>CLIENT</small>
                  <strong>Vue.js</strong>
                </div>

                <span class="architecture-arrow">→</span>

                <div class="architecture-node">
                  <small>HOSTING</small>
                  <strong>AWS S3</strong>
                </div>

                <span class="architecture-arrow">←</span>

                <div class="architecture-node">
                  <small>NETWORK</small>
                  <strong>Custom DNS</strong>
                </div>
              </div>

              <div class="technology-tags featured-tags">
                <span>Vue.js</span>
                <span>AWS</span>
                <span>REST APIs</span>
                <span>Git</span>
              </div>

            </article>
          </div>

        </section>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SelectedWork',

  data() {
    return {
      engineeringStats: [
        {
          value: '7+',
          label: 'Years of Experience'
        },
        {
          value: 'B.S.',
          label: 'Computer Science'
        },
        {
          value: 'DoD',
          label: 'Engineering Experience'
        }
      ],

      experiences: [
        {
          symbol: '</>',
          title: 'Full-Stack Application Development',
          description:
            'Developing and maintaining software across frontend interfaces, backend services, and relational databases, with an emphasis on maintainability and usability.',
          technologies: [
            'JavaScript',
            'Python',
            'MySQL',
            'HTML / CSS'
          ]
        },
        {
          symbol: '[ ]',
          title: 'Defense & Enterprise Software',
          description:
            'Professional software engineering experience within Department of Defense environments, contributing to enterprise applications and technical solutions.',
          technologies: [
            'Enterprise Systems',
            'DoD',
            'Software Engineering'
          ]
        },
        {
          symbol: '{ }',
          title: 'API Development & Integration',
          description:
            'Developing backend functionality, processing structured data, and integrating services to support communication between applications.',
          technologies: [
            'REST APIs',
            'Python',
            'JSON'
          ]
        },
        {
          symbol: '$_',
          title: 'Cloud & Web Deployment',
          description:
            'Building and deploying web applications, configuring cloud hosting, managing domain infrastructure, and troubleshooting application environments.',
          technologies: [
            'AWS S3',
            'Vue.js',
            'Git',
            'DNS'
          ]
        }
      ]
    };
  }
};
</script>

<style scoped>
.engineering-experience {
  width: 100%;
  padding-bottom: 60px;
  color: #111;
}

/* Header */

.engineering-header {
  margin-bottom: 40px;
}

.section-label {
  display: inline-block;
  background: #eaeaea;
  padding: 10px 14px;
  font-size: 12px;
  font-weight: 600;
}

.engineering-header h1 {
  font-size: 42px;
  font-weight: 800;
  line-height: 1.2;
  letter-spacing: -1.5px;
  margin: 24px 0 16px;
}

.engineering-header p {
  max-width: 650px;
  color: #777;
  font-size: 15px;
  line-height: 1.8;
}

/* Statistics */

.engineering-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
  padding: 30px 0;
  margin-bottom: 40px;
  border-top: 1px solid #ddd;
  border-bottom: 1px solid #ddd;
}

.engineering-stat h2 {
  font-size: 36px;
  font-weight: 800;
  margin: 0 0 8px;
}

.engineering-stat p {
  font-size: 13px;
  color: #777;
  margin: 0;
}

/* Experience Cards */

.engineering-section {
  margin-bottom: 48px;
}

.engineering-section-title {
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 2px;
  color: #888;
  margin-bottom: 24px;
}

.engineering-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
}

.engineering-card {
  display: flex;
  flex-direction: column;
  background: #fff;
  border: 1px solid #e1e1e1;
  padding: 28px;
  transition: transform 0.25s ease,
              border-color 0.25s ease,
              box-shadow 0.25s ease;
}

.engineering-card:hover {
  transform: translateY(-4px);
  border-color: #aaa;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.04);
}

.engineering-card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 24px;
}

.engineering-symbol {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  background: #f0f0f0;
  font-family: monospace;
  font-size: 18px;
  font-weight: 600;
}

.engineering-number {
  color: #aaa;
  font-size: 12px;
  font-family: monospace;
}

.engineering-card h2 {
  font-size: 20px;
  line-height: 1.4;
  font-weight: 700;
  margin: 0 0 14px;
}

.engineering-card p {
  font-size: 14px;
  color: #777;
  line-height: 1.8;
  margin: 0 0 24px;
}

/* Technology Tags */

.technology-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: auto;
}

.technology-tags span {
  background: #f2f2f2;
  color: #555;
  font-size: 11px;
  padding: 6px 10px;
}

/* Featured Implementation */

.featured-implementation {
  background: #202124;
  color: #fff;
  padding: 36px;
}

.featured-label {
  color: #aaa;
  font-size: 10px;
  letter-spacing: 2px;
}

.featured-implementation h2 {
  color: #fff;
  font-size: 30px;
  font-weight: 700;
  margin: 20px 0 12px;
}

.featured-implementation p {
  color: #bbb;
  font-size: 14px;
  line-height: 1.8;
}

/* Architecture Diagram */

.architecture-flow {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 14px;
  margin: 36px 0;
}

.architecture-node {
  flex: 1;
  min-width: 0;
  background: #303238;
  border: 1px solid #505158;
  padding: 20px 10px;
  text-align: center;
}

.architecture-node small {
  display: block;
  color: #aaa;
  font-size: 10px;
  letter-spacing: 1px;
  margin-bottom: 8px;
}

.architecture-node strong {
  font-size: 14px;
  color: #fff;
}

.architecture-arrow {
  color: #b7a4ed;
  font-size: 22px;
}

.featured-tags span {
  background: #303238;
  color: #ccc;
}

/* Responsive Layout */

@media (max-width: 768px) {
  .engineering-grid {
    grid-template-columns: 1fr;
  }

  .engineering-header h1 {
    font-size: 32px;
  }

  .engineering-stat h2 {
    font-size: 26px;
  }

  .engineering-stats {
    gap: 12px;
  }

  .engineering-card,
  .featured-implementation {
    padding: 24px;
  }

  .architecture-flow {
    flex-direction: column;
  }

  .architecture-node {
    width: 100%;
    box-sizing: border-box;
  }

  .architecture-arrow {
    transform: rotate(90deg);
  }
}

@media (prefers-reduced-motion: reduce) {
  .engineering-card {
    transition: none;
  }

  .engineering-card:hover {
    transform: none;
  }
}
</style>
