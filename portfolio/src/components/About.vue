<template>
  <div class="tokyo_tm_about">
    <div class="about_image">
      <img src="../assets/img/slider/almafi-1.jpg" alt="about" />
    </div>
    <!-- End .about_image -->

    <div class="description">
      <div class="description_inner">
        <div class="left">
          <h3 class="name">Rachel Martinez</h3>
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
          <ul>
            <li>
              <p><span>Location</span>Greater Salt Lake City Area, USA</p>
            </li>
            <li>
              <p>
                <span>Email</span>
                <a href="mailto:RachelMartinez101@gmail.com">RachelMartinez101@gmail.com</a>
              </p>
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
              <p><span style="padding-right:8px">Specialization</span>FullStack Software Engineering</p>
            </li>
            <li>
              <p><span style="padding-right:8px">Security Clearance</span>Active DoD Secret</p>
            </li>
            <li>
              <p><span style="padding-right:8px">Work Preference</span>Remote / Open to Relocation</p>
            </li>
            <li>
              <p><span>Languages</span>English</p>
            </li>
            <li>
              <p>
                <span>GitHub</span>
                <a href="https://github.com/rachelmartinez1" target="_blank" rel="noopener noreferrer">View GitHub</a>
              </p>
            </li>
            <li>
              <p>
                <span>LinkedIn</span>
                <a href="https://www.linkedin.com/in/rachel-martinez-slc/" target="_blank" rel="noopener noreferrer">Connect on LinkedIn</a>
              </p>
            </li>
          </ul>
          <div class="tokyo_tm_button">
            <button class="ib-button" @click="showModal">My Stats</button>
          </div>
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
                        ><span class="number">80%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:80%"></div>
                        </div>
                      </div>
                    </div>
                    <!-- End progress_inner -->
                    <div class="progress_inner">
                      <span
                        ><span class="label">Python</span
                        ><span class="number">70%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:70%"></div>
                        </div>
                      </div>
                    </div>
                    <!-- End progress_inner -->
                    <div class="progress_inner">
                      <span
                        ><span class="label">JavaScript</span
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
                        ><span class="label">VueJS</span
                        ><span class="number">70%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:70%"></div>
                        </div>
                      </div>
                    </div>
                    <!-- End progress_inner -->
                    <div class="progress_inner">
                      <span
                        ><span class="label">AWS Cloud Computing</span
                        ><span class="number">60%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:60%"></div>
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
                        ><span class="number">85%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:85%"></div>
                        </div>
                      </div>
                    </div>
                    <div class="progress_inner">
                      <span
                        ><span class="label">Personal Management</span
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
                        ><span class="label">Cognitive (Decision-making, Cognitive Readiness, Task Management)</span
                        ><span class="number">85%</span></span
                      >
                      <div class="background">
                        <div class="bar">
                          <div class="bar_in" style="width:85%"></div>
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

<style lang="scss"></style>
