<script setup>
const base = import.meta.env.BASE_URL

</script>

<template>
	<article class="about">
    <section>
		  <h1>Teaching Art is My Joy</h1>
      <img
        :src="`${base}students_in_studio/1616727134182blob.jpg`"
        alt="Placeholder left"
        class="float-left-img"
      />
		  <p class="about-text"><strong>Rabbitbrush Studio</strong> was established in 2007, in Rose Canyon, UT,
        in my small home studio surrounded by huge bushes of Rubber Rabbitbrush plants
        that bloomed bright yellow each fall.
        In 2014, I relocated to my more easily accessed current location in Taylorsville, UT, less than five minutes from the south Redwood Road exit of I-215.</p>

      <p class="about-text">I have nearly 50 years of art teaching experience and am now in my 20th year of operation as Rabbitbrush Studio.</p>
      <img
        :src="`${base}studio_scenes/IMG_5457.JPG`"
        alt="Placeholder right"
        class="float-right-img"
      />
        <p class="about-text">To enroll in any class, or get further information, please text message or call Annette at 801-879-7743.</p>
    </section>

  </article>
</template>

<style>
h1{
  padding-bottom: 1rem;
}

.about-text{
  padding: .3rem 0;
  text-align: justify;
}
/* Floated left image */
.float-left-img {
  float: left;
  margin: 0 1rem 1rem 0;
  width: 50%;
  aspect-ratio: 4/3;
  height: auto;
  object-fit: cover;
  border-radius: 8px;
}

/* Floated right image */
.float-right-img {
  float: right;
  margin: 0 0 1rem 1rem;
  width: 50%;
  aspect-ratio: 4/3;
  height: auto;
  object-fit: cover;
  border-radius: 8px;
}
</style>
