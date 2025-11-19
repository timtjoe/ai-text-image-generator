<script>
  import { fade, scale } from 'svelte/transition';
  
  let prompt = '';
  let imageUrl = '';
  let loading = false;
  let error = '';
  let showToast = false;
  let toastMessage = '';

  const generateImage = async () => {
    if (!prompt.trim()) return;
    
    loading = true;
    error = '';
    imageUrl = '';
    
    try {
      // Add random seed to bypass cache if user wants new variation
      const seed = Math.floor(Math.random() * 1000000);
      const encodedPrompt = encodeURIComponent(prompt);
      const url = `https://image.pollinations.ai/prompt/${encodedPrompt}?n=${seed}`;
      
      // Preload image to ensure it's ready before showing
      const img = new Image();
      img.onload = () => {
        imageUrl = url;
        loading = false;
      };
      img.onerror = () => {
        error = 'Failed to generate image. Please try again.';
        loading = false;
      };
      img.src = url;
      
    } catch (e) {
      error = e.message;
      loading = false;
    }
  };

  const downloadImage = async () => {
    if (!imageUrl) return;
    
    try {
      const response = await fetch(imageUrl);
      const blob = await response.blob();
      const url = window.URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `generated-image-${Date.now()}.jpg`;
      document.body.appendChild(a);
      a.click();
      window.URL.revokeObjectURL(url);
      document.body.removeChild(a);
      showNotification('Image downloaded successfully!');
    } catch (e) {
      showNotification('Failed to download image.');
    }
  };

  const shareImage = async () => {
    if (!imageUrl) return;

    try {
      if (navigator.share) {
        await navigator.share({
          title: 'Generated Image',
          text: `Check out this image I generated: "${prompt}"`,
          url: imageUrl
        });
      } else {
        await navigator.clipboard.writeText(imageUrl);
        showNotification('Image URL copied to clipboard!');
      }
    } catch (e) {
      console.error('Error sharing:', e);
    }
  };

  const showNotification = (msg) => {
    toastMessage = msg;
    showToast = true;
    setTimeout(() => {
      showToast = false;
    }, 3000);
  };
</script>

<main class="app-container">
  <div class="glass-panel">
    <header>
      <h1>Imagine AI</h1>
      <p class="subtitle">Transform your words into stunning visuals</p>
    </header>

    <div class="input-group">
      <textarea 
        bind:value={prompt} 
        placeholder="Describe what you want to see... (e.g., 'A cyberpunk cat in a neon city')"
        on:keydown={(e) => e.key === 'Enter' && !e.shiftKey && (e.preventDefault(), generateImage())}
      ></textarea>
      
      <button on:click={generateImage} disabled={loading || !prompt.trim()}>
        {#if loading}
          Generating...
        {:else}
          ✨ Generate Art
        {/if}
      </button>
    </div>
  </div>

  <div class="glass-panel">
    <div class="image-container">
      {#if loading}
        <div class="loader"></div>
      {:else if imageUrl}
        <img 
          src={imageUrl} 
          alt={prompt} 
          class="generated-image"
          transition:fade
        />
      {:else if error}
        <div class="placeholder" style="color: #ff6b6b">
          <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><line x1="12" y1="8" x2="12" y2="12"></line><line x1="12" y1="16" x2="12.01" y2="16"></line></svg>
          <p>{error}</p>
        </div>
      {:else}
        <div class="placeholder">
          <svg xmlns="http://www.w3.org/2000/svg" width="64" height="64" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect><circle cx="8.5" cy="8.5" r="1.5"></circle><polyline points="21 15 16 10 5 21"></polyline></svg>
          <p>Your masterpiece will appear here</p>
        </div>
      {/if}
    </div>

    {#if imageUrl && !loading}
      <div class="actions" transition:scale>
        <button class="btn-secondary" on:click={downloadImage}>
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" y1="15" x2="12" y2="3"></line></svg>
          Download
        </button>
        <button class="btn-secondary" on:click={shareImage}>
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="18" cy="5" r="3"></circle><circle cx="6" cy="12" r="3"></circle><circle cx="18" cy="19" r="3"></circle><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"></line><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"></line></svg>
          Share
        </button>
      </div>
    {/if}
  </div>

  {#if showToast}
    <div class="toast">
      {toastMessage}
    </div>
  {/if}
</main>
