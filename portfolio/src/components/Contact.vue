<template>
  <div class="tokyo_tm_contact">
    <div class="tokyo_tm_title">
      <div class="title_flex">
        <div class="left">
          <span>Contact</span>
        </div>
      </div>
    </div>
    <!-- End Title -->

    <div class="map_wrap">
      <iframe
        id="gmap_canvas"
        :src="mapUrl"
        marginheight="0"
        marginwidth="0"
      ></iframe>
    </div>
    <!-- End Google Map -->

    <p class="contact-intro">
      Have an opportunity, an interesting project, or just want to connect? I'd love to hear from you!
    </p>
    <br/>

    <form
      v-if="!submitSuccess"
      class="portfolio-contact-form"
      :action="formspreeUrl"
      method="POST"
      @submit.prevent="onSubmit"
    >
      <div class="contact-form-row">
        <div class="contact-field">
          <label for="contact-name">Your Name</label>
          <input
            id="contact-name"
            type="text"
            name="name"
            placeholder="Jane Smith"
            autocomplete="name"
            required
          />
        </div>

        <div class="contact-field">
          <label for="contact-email">Your Email</label>
          <input
            id="contact-email"
            type="email"
            name="email"
            placeholder="jane@company.com"
            autocomplete="email"
            required
          />
        </div>
      </div>

      <div class="contact-field">
        <label for="contact-subject">Subject</label>
        <input
          id="contact-subject"
          type="text"
          name="subject"
          placeholder="What would you like to discuss?"
          required
        />
      </div>

      <div class="contact-field">
        <label for="contact-message">Your Message</label>
        <textarea
          id="contact-message"
          name="message"
          placeholder="Tell me a little about what you have in mind..."
          rows="6"
          required
        ></textarea>
      </div>

      <button
        type="submit"
        class="contact-submit"
        :disabled="isSubmitting"
      >
        {{ isSubmitting ? 'Sending...' : 'Send Message' }}
        <span aria-hidden="true">↗</span>
      </button>

      <p v-if="submitError" class="submit-error" role="alert">
        {{ submitError }}
      </p>

      <p class="contact-alternative">
        Prefer email?
        <a href="mailto:RachelMartinez101@gmail.com">
          RachelMartinez101@gmail.com
        </a>
      </p>
    </form>
    <!-- END FIELDS -->
    <div v-else class="contact-success" role="status">

      <h2>MESSAGE SENT.</h2>

      <p style="margin-bottom: 20px;
                margin-top: 15px;"
                >
        Thank you for reaching out!
        I look forward to connecting with you.
      </p>

      <button
        type="button"
        class="contact-submit"
        @click="submitSuccess = false"
      >
        Send another message
        <span aria-hidden="true">↗</span>
      </button>
    </div>
  </div>
  <!-- END SUCCESS MESSAGE -->
</template>


<script>
export default {
  name: 'Contact',

  data() {
    return {
      isSubmitting: false,
      submitSuccess: false,
      submitError: ''
    };
  },
  computed: {
    mapUrl() {
      return `https://www.google.com/maps/embed/v1/place?q=place_id:ChIJ7THRiJQ9UocRyjFNSKC3U1s&key=${process.env.VUE_APP_GOOGLE_MAPS_API_KEY}`;
    },
    formspreeUrl() {
      return `https://formspree.io/f/${process.env.VUE_APP_FORMSPREE_ID}`;
    }
  },

  methods: {
    async onSubmit(event) {
      if (this.isSubmitting) return;

      const form = event.target;

      this.isSubmitting = true;
      this.submitError = '';
      this.submitSuccess = false;

      try {
        const response = await fetch(form.action, {
          method: 'POST',
          body: new FormData(form),
          headers: {
            Accept: 'application/json'
          }
        });

        if (response.status === 429) {
          throw new Error(
            'Too many requests. Please try again later.'
          );
        }

        if (!response.ok) {
          throw new Error(
            'Unable to send your message. Please try again.'
          );
        }

        form.reset();
        this.submitSuccess = true;

      } catch (error) {
        this.submitError = error.message;
      } finally {
        this.isSubmitting = false;
      }
    },

    resetForm() {
      this.submitSuccess = false;
      this.submitError = '';
      this.isSubmitting = false;
    }
  }
};
</script>


<style scoped>
  .contact-intro {
    max-width: 540px;
    color: #777;
    font-size: 15px;
    line-height: 1.8;
    font-style: italic;
  }

  .portfolio-contact-form {
  display: flex;
  flex-direction: column;
  gap: 15px;
  margin-top: 32px;
  width: 100%;
}

.contact-form-row {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
}

.contact-field {
  display: flex;
  flex-direction: column;
  gap: 10px;
  min-width: 0;
}

.contact-field label {
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  color: #444;
}

.contact-field input,
.contact-field textarea {
  width: 100%;
  box-sizing: border-box;
  padding: 16px 18px;
  border: 1px solid #ccc;
  border-radius: 0;
  background: transparent;
  font-family: inherit;
  font-size: 14px;
  color: #111;
  transition: border-color 0.25s ease,
              background 0.25s ease;
}

.contact-field input::placeholder,
.contact-field textarea::placeholder {
  color: #999;
  font-style: italic;
}

.contact-field input:focus,
.contact-field textarea:focus {
  outline: none;
  border-color: #111;
  background: #fff;
}

.contact-field textarea {
  min-height: 160px;
  resize: vertical;
}

.contact-submit {
  display: inline-flex;
  align-items: center;
  justify-content: space-between;
  align-self: flex-start;
  gap: 40px;
  padding: 16px 28px;
  background: #111;
  color: #fff;
  border: 1px solid #111;
  font-family: inherit;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.25s ease;
}

.contact-submit span {
  font-size: 20px;
  transition: transform 0.25s ease;
}

.contact-submit:hover {
  background: transparent;
  color: #111;
}

.contact-submit:hover span {
  transform: translate(3px, -3px);
}

.contact-submit:focus-visible {
  outline: 2px solid #9271cf;
  outline-offset: 4px;
}

.contact-alternative {
  border-top: 1px solid #ddd;
  padding-top: 20px;
  font-size: 13px;
  color: #777;
}

.contact-alternative a {
  color: #111;
  text-decoration: underline;
  overflow-wrap: anywhere;
}

@media (max-width: 768px) {
  .contact-form-row {
    grid-template-columns: 1fr;
  }

  .contact-submit {
    width: 100%;
  }
}
</style>
