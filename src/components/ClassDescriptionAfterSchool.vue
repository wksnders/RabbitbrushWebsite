
<script setup>


</script>
<template>

<section id="after-school-art-class">
      <h3 class="desc-header">The After School Art Class</h3>
      <ul class="info-list">
        <li>
          <img src="@/components/icons/bi--people-fill.svg" alt="Group Icon" />
          <h5>For students ages 7 through high school</h5>
        </li>
        <li>
          <img src="@/components/icons/bi--calendar-event-fill.svg" alt="Calendar Icon" />
          <h5>Every Wednesday</h5>
        </li>
        <li>
          <img src="@/components/icons/bi--clock-fill.svg" alt="Clock Icon" />
          <h5>4:30 – 6:00 P.M.</h5>
        </li>
        <li>
          <img src="@/components/icons/bi--currency-dollar.svg" alt="Dollar Icon" />
          <h5>
            $65/month
          </h5>
        </li>
      </ul>
      <p class="desc-text">Tuition is $65.00 per month for 3 to 5 classes each month. I am unable to accommodate make-up classes for students who miss a class. All supplies and clay firings are included in the monthly tuition.</p>
      <p class="desc-text"> In this class, we use: graphite and colored pencils, pen and ink, watercolor, pastels, acrylics, and hand-building sculpture with ceramic clay about 2 times per year.</p>
  </section>
  </template>


<style>

.card {
  background-color: var(--color-background);
  border: 1px solid var(--color-border);
  border-radius: 8px;
  overflow: hidden;
  width: 320px;
  display: flex;
  flex-direction: column;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}

.card-header {
  padding: 16px;
  background-color: var(--color-background-mute);
  border-bottom: 1px solid var(--color-border);
}

.card-header h3 {
  margin-bottom: 8px;
}

.card-header p {
  font-size: 0.95rem;
  color: var(--vt-c-text-light-2);
}

.card-header .light {
  color: var(--color-text-accent);
}

.card-image-container {
  width: 100%;
  height: 200px;
  overflow: hidden;
}

.card-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.card-footer {
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.card-footer-details{
  display: flex;
  justify-content: space-between;
  gap: 10px;
}

.card-footer-details p {
  margin-bottom: 4px;
  font-size: 0.95rem;
}

.card-footer-buttons {
  display: flex;
  justify-content: space-between;
  gap: 10px;
}

.card-footer-buttons button {
  flex: 1;
  padding: 8px 12px;
  font-size: 0.95rem;
  border-radius: 4px;
  cursor: pointer;
  transition: background-color 0.2s ease, border-color 0.2s ease;
}

.card-footer-buttons > button:first-child {
  color: var(--color-text-accent-background);
  background-color: var(--color-background-accent);
}
.card-footer-buttons button:hover {
  color: var(--color-text-accent-background);
  background-color: var(--color-text-accent);
}

</style>
