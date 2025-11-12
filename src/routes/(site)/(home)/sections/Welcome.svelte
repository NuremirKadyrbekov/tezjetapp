<script lang="ts">
	// Hero section data
	const heroTitle = 'Welcome to TezJet';
	const heroSubtitle = 'Your Gateway to Amazing Experiences';

	// Features data
	const features = [
		{
			icon: '🚀',
			title: 'Fast & Reliable',
			description: 'Lightning-fast performance with 99.9% uptime guarantee'
		},
		{
			icon: '🔒',
			title: 'Secure',
			description: 'Enterprise-grade security to protect your data'
		},
		{
			icon: '💡',
			title: 'Innovative',
			description: 'Cutting-edge technology and features'
		},
		{
			icon: '🌍',
			title: 'Global Reach',
			description: 'Available worldwide with local support'
		}
	];

	// Services data
	const services = [
		{
			title: 'Premium Service',
			description: 'Get access to premium features and priority support',
			price: '$29/mo'
		},
		{
			title: 'Business Service',
			description: 'Perfect for growing businesses with advanced needs',
			price: '$99/mo'
		},
		{
			title: 'Enterprise Service',
			description: 'Custom solutions for large organizations',
			price: 'Custom'
		}
	];

	// Stats data
	const stats = [
		{ value: '10K+', label: 'Active Users' },
		{ value: '50+', label: 'Countries' },
		{ value: '99.9%', label: 'Uptime' },
		{ value: '24/7', label: 'Support' }
	];
</script>

<div class="home-page">
	<!-- Hero Section -->
	<section class="hero">
		<div class="container">
			<h1 class="hero-title">{heroTitle}</h1>
			<p class="hero-subtitle">{heroSubtitle}</p>
			<div class="hero-buttons">
				<a href="/auth/register" class="btn btn-primary">Get Started</a>
				<a href="#features" class="btn btn-secondary">Learn More</a>
			</div>
		</div>
	</section>

	<!-- Stats Section -->
	<section class="stats">
		<div class="container">
			<div class="stats-grid">
				{#each stats as stat}
					<div class="stat-item">
						<div class="stat-value">{stat.value}</div>
						<div class="stat-label">{stat.label}</div>
					</div>
				{/each}
			</div>
		</div>
	</section>

	<!-- Features Section -->
	<section id="features" class="features">
		<div class="container">
			<h2 class="section-title">Why Choose Us</h2>
			<div class="features-grid">
				{#each features as feature}
					<div class="feature-card">
						<div class="feature-icon">{feature.icon}</div>
						<h3 class="feature-title">{feature.title}</h3>
						<p class="feature-description">{feature.description}</p>
					</div>
				{/each}
			</div>
		</div>
	</section>

	<!-- Services Section -->
	<section class="services">
		<div class="container">
			<h2 class="section-title">Our Services</h2>
			<div class="services-grid">
				{#each services as service}
					<div class="service-card">
						<h3 class="service-title">{service.title}</h3>
						<p class="service-description">{service.description}</p>
						<div class="service-price">{service.price}</div>
						<button class="btn btn-outline">Choose Plan</button>
					</div>
				{/each}
			</div>
		</div>
	</section>

	<!-- CTA Section -->
	<section class="cta">
		<div class="container">
			<h2 class="cta-title">Ready to Get Started?</h2>
			<p class="cta-description">Join thousands of satisfied customers today</p>
			<a href="/auth/register" class="btn btn-primary btn-large">Sign Up Now</a>
		</div>
	</section>
</div>

<style>
	.home-page {
		width: 100%;
	}

	.container {
		max-width: 1200px;
		margin: 0 auto;
		padding: 0 2rem;
	}

	/* Hero Section */
	.hero {
		background: #000000;
		color: white;
		padding: 8rem 0;
		text-align: center;
	}

	.hero-title {
		font-size: 3.5rem;
		font-weight: bold;
		margin-bottom: 1rem;
		animation: fadeInUp 0.8s ease-out;
	}

	.hero-subtitle {
		font-size: 1.5rem;
		margin-bottom: 2rem;
		opacity: 0.9;
		animation: fadeInUp 0.8s ease-out 0.2s backwards;
	}

	.hero-buttons {
		display: flex;
		gap: 1rem;
		justify-content: center;
		animation: fadeInUp 0.8s ease-out 0.4s backwards;
	}

	/* Stats Section */
	.stats {
		background: #0a0a0a;
		padding: 4rem 0;
	}

	.stats-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
		gap: 2rem;
		text-align: center;
	}

	.stat-value {
		font-size: 2.5rem;
		font-weight: bold;
		color: #9333ea;
		margin-bottom: 0.5rem;
	}

	.stat-label {
		font-size: 1rem;
		color: #a0a0a0;
	}

	/* Features Section */
	.features {
		background: #000000;
		padding: 6rem 0;
	}

	.section-title {
		font-size: 2.5rem;
		font-weight: bold;
		text-align: center;
		margin-bottom: 3rem;
		color: #ffffff;
	}

	.features-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
		gap: 2rem;
	}

	.feature-card {
		padding: 2rem;
		text-align: center;
		border-radius: 12px;
		background: #1a1a1a;
		border: 1px solid #2a2a2a;
		transition:
			transform 0.3s ease,
			box-shadow 0.3s ease,
			border-color 0.3s ease;
	}

	.feature-card:hover {
		transform: translateY(-8px);
		box-shadow: 0 12px 24px rgba(147, 51, 234, 0.3);
		border-color: #9333ea;
	}

	.feature-icon {
		font-size: 3rem;
		margin-bottom: 1rem;
	}

	.feature-title {
		font-size: 1.5rem;
		font-weight: bold;
		margin-bottom: 1rem;
		color: #ffffff;
	}

	.feature-description {
		color: #a0a0a0;
		line-height: 1.6;
	}

	/* Services Section */
	.services {
		background: #0a0a0a;
		padding: 6rem 0;
	}

	.services-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
		gap: 2rem;
	}

	.service-card {
		background: #1a1a1a;
		padding: 2.5rem;
		border-radius: 12px;
		text-align: center;
		border: 1px solid #2a2a2a;
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
		transition:
			transform 0.3s ease,
			box-shadow 0.3s ease,
			border-color 0.3s ease;
	}

	.service-card:hover {
		transform: translateY(-8px);
		box-shadow: 0 12px 24px rgba(147, 51, 234, 0.3);
		border-color: #9333ea;
	}

	.service-title {
		font-size: 1.75rem;
		font-weight: bold;
		margin-bottom: 1rem;
		color: #ffffff;
	}

	.service-description {
		color: #a0a0a0;
		margin-bottom: 1.5rem;
		line-height: 1.6;
	}

	.service-price {
		font-size: 2rem;
		font-weight: bold;
		color: #9333ea;
		margin-bottom: 1.5rem;
	}

	/* CTA Section */
	.cta {
		background: linear-gradient(135deg, #9333ea 0%, #7c3aed 100%);
		color: white;
		padding: 6rem 0;
		text-align: center;
	}

	.cta-title {
		font-size: 2.5rem;
		font-weight: bold;
		margin-bottom: 1rem;
	}

	.cta-description {
		font-size: 1.25rem;
		margin-bottom: 2rem;
		opacity: 0.9;
	}

	/* Buttons */
	.btn {
		display: inline-block;
		padding: 0.75rem 2rem;
		border-radius: 8px;
		text-decoration: none;
		font-weight: 600;
		transition: all 0.3s ease;
		border: 2px solid transparent;
		cursor: pointer;
		font-size: 1rem;
	}

	.btn-primary {
		background: #9333ea;
		color: white;
	}

	.btn-primary:hover {
		background: #7c3aed;
		transform: translateY(-2px);
		box-shadow: 0 8px 16px rgba(147, 51, 234, 0.4);
	}

	.btn-secondary {
		background: transparent;
		color: white;
		border-color: white;
	}

	.btn-secondary:hover {
		background: white;
		color: #9333ea;
	}

	.btn-outline {
		background: transparent;
		color: #9333ea;
		border-color: #9333ea;
	}

	.btn-outline:hover {
		background: #9333ea;
		color: white;
	}

	.btn-large {
		padding: 1rem 3rem;
		font-size: 1.125rem;
	}

	/* Animations */
	@keyframes fadeInUp {
		from {
			opacity: 0;
			transform: translateY(30px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	/* Responsive */
	@media (max-width: 768px) {
		.hero-title {
			font-size: 2.5rem;
		}

		.hero-subtitle {
			font-size: 1.25rem;
		}

		.hero-buttons {
			flex-direction: column;
			align-items: center;
		}

		.btn {
			width: 100%;
			max-width: 300px;
		}

		.section-title {
			font-size: 2rem;
		}

		.stats-grid,
		.features-grid,
		.services-grid {
			grid-template-columns: 1fr;
		}
	}
</style>
