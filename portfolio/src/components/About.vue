<template>
  <div class="tokyo_tm_about">
    <div class="about_image">
      <img src="../assets/img/slider/almafi-1.jpg" alt="about" />
    </div>
    <!-- End .about_image -->

    <div class="description">
      <div class="description_inner">
        <div class="left">
          <h4 class="name">Rachel Martinez</h4>
          <p>
            I'm a full-stack software engineer with over <b>7 years</b> of experience building scalable web applications, distributed systems, and cloud-native solutions across commercial and defense industries.
            My expertise spans <b>modern frontend development, backend architecture, REST APIs, cloud infrastructure, and DevOps automation</b>. I enjoy solving complex technical challenges and transforming ideas into secure, intuitive, and maintainable software.
            With a <b>Bachelor of Science in Computer Science</b> from Weber State University, I bring a strong technical foundation, a collaborative mindset, and a commitment to continuous learning.
            I'm passionate about building meaningful <b>technology</b> and working with <b>teams that value innovation, quality, and thoughtful</b> engineering.
            
            <br/>
            <br/>
            Let's build something great.
          </p>
        </div>
        <!-- End .left -->

        <div class="right">
          <ul class="profile-details">
            <li>
              <p><span>Location</span>Salt Lake City Area, USA</p>
            </li>
            <li>
              <p><span>Education</span>B.S. in Computer Science</p>
            </li>
            <li>
              <p><span>University</span>Weber State University</p>
            </li>
            <li>
              <p><span>Experience</span>7+ Years</p>
            </li>
            <li>
              <p><span>Specialization</span>Full-Stack Software Engineering</p>
            </li>
            <li>
              <p><span>Security Clearance</span>Active DoD Secret</p>
            </li>
            <li>
              <p><span>Availability</span>Remote / Open to Relocation</p>
            </li>
          </ul>
          <!-- End of List-->

          <button
            type="button"
            class="stats-button stats-margin"
            @click="showModal"
          >
            My Stats
            <span aria-hidden="true">↗</span>
          </button>
          <!-- End ul -->
        </div>
        <!-- End .right -->
      </div>
    </div>

    <!-- Start Modalbox -->
    <transition name="fade">
      <!-- Modal -->
      <div
        :class="{ 'modal-mask': isActive }"
        id="modal"
        @click="closeModal"
        v-if="isVisible"
      >
        <div
          class="modal-dialog modal-dialog-centered modal-dialog-scrollable modal-user"
          @click.stop
        >
          <div class="modal-content">
            <div class="tokyo_tm_modalbox_about">
              <div class="close" @click="closeModal">
                <img
                  class="svg"
                  src="../assets/img/svg/cancel.svg"
                  alt="cancel-img"
                />
              </div>
              <!-- End .close -->
              <div class="my_box">
                <div class="left">
                  <div class="about_title">
                    <h3>Technical Skills</h3>
                  </div>
                  <!-- End .abut_title -->
                  <div class="tokyo_progress">
                    <div class="progress_inner">
                      <span
                        ><span class="label">MySQL</span
                        ><span class="number">83%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:83%"></div>
                        </div>
                      </div>
                    </div>
                    <!-- End progress_inner -->
                    <div class="progress_inner">
                      <span
                        ><span class="label">Python</span
                        ><span class="number">85%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:85%"></div>
                        </div>
                      </div>
                    </div>
                    <!-- End progress_inner -->
                    <div class="progress_inner">
                      <span
                        ><span class="label">JavaScript</span
                        ><span class="number">90%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:90%"></div>
                        </div>
                      </div>
                    </div>
                    <!-- End progress_inner -->
                    <div class="progress_inner">
                      <span
                        ><span class="label">VueJS</span
                        ><span class="number">77%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:77%"></div>
                        </div>
                      </div>
                    </div>
                    <!-- End progress_inner -->
                    <div class="progress_inner">
                      <span
                        ><span class="label">AWS Cloud Computing</span
                        ><span class="number">75%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:75%"></div>
                        </div>
                      </div>
                    </div>
                    <!-- End progress_inner -->
                    <div class="progress_inner">
                      <span
                        ><span class="label">Git</span
                        ><span class="number">85%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:85%"></div>
                        </div>
                      </div>
                    </div>
                    <!-- End progress_inner -->
                  </div>
                  <!-- End .tokyo_progress -->
                </div>
                <!-- End .left -->
                <div class="right">
                  <div class="about_title">
                    <h3>Non-Technical Skills</h3>
                  </div>
                  <div class="tokyo_progress">
                    <div class="progress_inner">
                      <span
                        ><span class="label">Social (Teamwork, Leadership, Communication)</span
                        ><span class="number">90%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:90%"></div>
                        </div>
                      </div>
                    </div>
                    <div class="progress_inner">
                      <span
                        ><span class="label">Personal Management</span
                        ><span class="number">93%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:93%"></div>
                        </div>
                      </div>
                    </div>
                    <div class="progress_inner">
                      <span
                        ><span class="label">Cognitive (Decision-making, Cognitive Readiness, Task Management)</span
                        ><span class="number">90%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:90%"></div>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
                <!-- End .right -->
              </div>
            </div>
            <!-- End .tokyo_tm_modalbox_about -->
          </div>
        </div>
      </div>
    </transition>
    <!-- End Modalbox -->
  </div>
</template>

<script>
export default {
  components: {
    
  },
  data() {
    return {
      isActive: false,
      isVisible: false,
    };
  },
  methods: {
    showModal: function() {
      this.isActive = true;
      this.isVisible = true;
    },
    closeModal: function() {
      this.isActive = false;
      this.isVisible = false;
    },
  },
};
</script>

<style scoped>
  .stats-margin {
    margin-top: 25px;
  }

  .stats-button {
    display: inline-flex;
    align-items: center;
    justify-content: space-between;
    gap: 40px;
    padding: 16px 28px;
    background: #111;
    color: #fff;
    border: 1px solid #111;
    font-family: inherit;
    font-size: 14px;
    font-weight: 500;
    text-decoration: none;
    cursor: pointer;
    transition: all 0.25s ease;
  }

  .stats-button span {
    font-size: 20px;
    transition: transform 0.25s ease;
  }

  .stats-button:hover {
    background: transparent;
    color: #111;
  }

  .stats-button:hover span {
    transform: translate(3px, -3px);
  }

  .stats-button:focus-visible {
    outline: 2px solid #9271cf;
    outline-offset: 4px;
  }

  .stats-button:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  @media (prefers-reduced-motion: reduce) {
    .stats-button,
    .stats-button span {
      transition: none;
    }

    .stats-button:hover span {
      transform: none;
    }
  }

  .profile-details {
  list-style: none;
  padding: 0;
  margin: 0;
}

.profile-details li {
  width: 100%;
  padding: 14px 0;
  margin: 0;
  border-bottom: 1px solid #e0e0e0;
}

.profile-details li p {
  display: grid;
  grid-template-columns: 38% minmax(0, 1fr);
  gap: 16px;
  align-items: start;
  margin: 0;
  font-size: 14px;
  line-height: 1.6;
  color: #777;
  overflow-wrap: anywhere;
}

.profile-details li p span {
  display: block;
  width: auto;
  min-width: 0;
  margin: 0;
  padding: 0;
  font-weight: 600;
  color: #111;
}

@media (max-width: 480px) {
  .profile-details li p {
    grid-template-columns: 1fr;
    gap: 4px;
  }
}
</style>
