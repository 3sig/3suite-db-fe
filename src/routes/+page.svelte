<div class="p-8">
  <!-- Hero Section -->
  <div class="hero bg-base-200 rounded-lg mb-8">
    <div class="hero-content text-center">
      <div class="max-w-md">
        <h1 class="text-5xl font-bold">Welcome to daisyUI</h1>
        <p class="py-6">Discover beautiful and accessible UI components built with Tailwind CSS</p>
        <button class="btn btn-primary">Get Started</button>
      </div>
    </div>
  </div>

  <!-- Buttons Section -->
  <div class="mb-8">
    <h2 class="text-2xl font-bold mb-4">Buttons</h2>
    <div class="flex flex-wrap gap-4">
      <button class="btn btn-primary">Primary</button>
      <button class="btn btn-secondary">Secondary</button>
      <button class="btn btn-accent">Accent</button>
      <button class="btn btn-outline">Outline</button>
      <button class="btn btn-ghost">Ghost</button>
      <button class="btn btn-link">Link</button>
    </div>
  </div>

  <!-- Cards Section -->
  <div class="mb-8">
    <h2 class="text-2xl font-bold mb-4">Cards</h2>
    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
      <div class="card bg-base-200 shadow-xl">
        <div class="card-body">
          <h2 class="card-title">Card Title</h2>
          <p>This is a sample card with some content</p>
          <div class="card-actions justify-end">
            <button class="btn btn-primary">Action</button>
          </div>
        </div>
      </div>
      <div class="card bg-base-200 shadow-xl">
        <figure><img src="https://picsum.photos/400/300" alt="Sample" /></figure>
        <div class="card-body">
          <h2 class="card-title">Card with Image</h2>
          <p>Cards can include images</p>
        </div>
      </div>
    </div>
  </div>

  <!-- Form Elements -->
  <div class="mb-8">
    <h2 class="text-2xl font-bold mb-4">Form Elements</h2>
    <div class="form-control w-full max-w-xs mb-4">
      <label class="label">
        <span class="label-text">What is your name?</span>
      </label>
      <input type="text" placeholder="Type here" class="input input-bordered w-full max-w-xs" />
    </div>
    <div class="form-control w-full max-w-xs mb-4">
      <label class="label">
        <span class="label-text">Pick a file</span>
      </label>
      <input type="file" class="file-input file-input-bordered w-full max-w-xs" />
    </div>
    <div class="form-control w-full max-w-xs mb-4">
      <label class="label">
        <span class="label-text">Select an option</span>
      </label>
      <select class="select select-bordered">
        <option disabled selected>Pick one</option>
        <option>Option 1</option>
        <option>Option 2</option>
        <option>Option 3</option>
      </select>
    </div>
    <textarea class="textarea textarea-bordered w-full max-w-xs" placeholder="Your message"></textarea>
  </div>

  <!-- Badges and Status -->
  <div class="mb-8">
    <h2 class="text-2xl font-bold mb-4">Badges & Status</h2>
    <div class="flex flex-wrap gap-4">
      <div class="badge badge-primary">Primary</div>
      <div class="badge badge-secondary">Secondary</div>
      <div class="badge badge-success">Success</div>
      <div class="badge badge-warning">Warning</div>
      <div class="badge badge-error">Error</div>
    </div>
  </div>

  <!-- Alerts -->
  <div class="mb-8">
    <h2 class="text-2xl font-bold mb-4">Alerts</h2>
    <div class="space-y-4">
      <div role="alert" class="alert alert-info">
        <span>This is an info alert</span>
      </div>
      <div role="alert" class="alert alert-success">
        <span>This is a success alert</span>
      </div>
      <div role="alert" class="alert alert-warning">
        <span>This is a warning alert</span>
      </div>
      <div role="alert" class="alert alert-error">
        <span>This is an error alert</span>
      </div>
    </div>
  </div>

  <!-- Progress & Loading -->
  <div class="mb-8">
    <h2 class="text-2xl font-bold mb-4">Progress & Loading</h2>
    <div class="space-y-4">
      <progress class="progress progress-primary w-full" value="45" max="100"></progress>
      <progress class="progress progress-secondary w-full" value="75" max="100"></progress>
      <div class="flex gap-4">
        <span class="loading loading-spinner loading-xs"></span>
        <span class="loading loading-spinner loading-sm"></span>
        <span class="loading loading-spinner loading-md"></span>
        <span class="loading loading-spinner loading-lg"></span>
      </div>
    </div>
  </div>

  <!-- Dropdowns -->
  <div class="mb-8">
    <h2 class="text-2xl font-bold mb-4">Dropdown</h2>
    <details class="dropdown">
      <summary class="btn m-1">Click me</summary>
      <ul class="dropdown-content z-[1] menu p-2 shadow bg-base-100 rounded-box w-52">
        <li><a>Item 1</a></li>
        <li><a>Item 2</a></li>
        <li><a>Item 3</a></li>
      </ul>
    </details>
  </div>

  <!-- Footer -->
  <footer class="footer footer-center p-4 bg-base-200 text-base-content rounded-lg">
    <div>
      <p>Copyright © 2024 - All rights reserved</p>
    </div>
  </footer>
</div>
