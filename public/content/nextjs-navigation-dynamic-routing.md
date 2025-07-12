---
id: 6
title: Next.js Navigation with Dynamic Routing
description: Learn how to navigate between pages in Next.js using useRouter, params, and dynamic routing with ID-based navigation
slug: nextjs-navigation-dynamic-routing
date: 12/07/2025
author: Harry
image: /nextjs.jpg

---

<!-- Master the art of navigation in Next.js! This comprehensive guide will teach you how to navigate between pages using useRouter, handle dynamic parameters, and implement smooth page transitions in your blog application. -->

## Introduction to Next.js Navigation

Next.js provides powerful routing capabilities that make navigation between pages seamless and efficient. In this tutorial, we'll explore how to navigate to different pages using button clicks, handle dynamic routing with IDs, and manage URL parameters effectively.

### Why Learn Next.js Navigation?

- **Client-Side Navigation**: Fast page transitions without full page reloads
- **Dynamic Routing**: Create flexible URL structures with parameters
- **SEO-Friendly**: Proper URL structure for better search engine optimization
- **User Experience**: Smooth navigation enhances user interaction

## Setting Up Next.js Router

To get started with Next.js navigation, you'll need to understand the core routing concepts:

1. **File-based Routing**: Next.js uses the file system for routing
2. **useRouter Hook**: Programmatic navigation and access to router object
3. **Dynamic Routes**: Create pages with dynamic parameters using brackets [id]

### Basic Router Setup

```jsx showLineNumbers
import { useRouter } from 'next/router';

function MyComponent() {
  const router = useRouter();
  
  // Access current route information
  console.log(router.pathname); // Current path
  console.log(router.query);    // Query parameters
  console.log(router.asPath);   // Full path with query
  
  return <div>Navigation Component</div>;
}
```

## Basic Navigation with useRouter

Let's start with simple page navigation using the useRouter hook:

### Navigating to Static Routes

```jsx showLineNumbers
import { useRouter } from 'next/router';

function NavigationExample() {
  const router = useRouter();
  
  const handleNavigation = () => {
    // Navigate to a static route
    router.push('/about');
  };
  
  return (
    <div>
      <h1>Welcome to My Blog</h1>
      <button onClick={handleNavigation}>
        Go to About Page
      </button>
    </div>
  );
}

export default NavigationExample;
```

### Different Navigation Methods

```jsx showLineNumbers
import { useRouter } from 'next/router';

function NavigationMethods() {
  const router = useRouter();
  
  const handlePush = () => {
    // Adds new entry to history stack
    router.push('/contact');
  };
  
  const handleReplace = () => {
    // Replaces current entry in history stack
    router.replace('/contact');
  };
  
  const handleBack = () => {
    // Go back to previous page
    router.back();
  };
  
  return (
    <div>
      <button onClick={handlePush}>Push to Contact</button>
      <button onClick={handleReplace}>Replace with Contact</button>
      <button onClick={handleBack}>Go Back</button>
    </div>
  );
}
```

## Dynamic Routing with ID Parameters

Now let's explore how to navigate to pages with dynamic parameters, perfect for blog posts or product pages:

### File Structure for Dynamic Routes

```
pages/
├── index.js
├── blog/
│   ├── index.js
│   └── [id].js    // Dynamic route for blog posts
└── post/
    └── [slug].js  // Dynamic route with slug
```

### Creating Dynamic Blog Post Pages

```jsx showLineNumbers
// pages/blog/[id].js
import { useRouter } from 'next/router';
import { useEffect, useState } from 'react';

function BlogPost() {
  const router = useRouter();
  const { id } = router.query;
  const [post, setPost] = useState(null);
  
  useEffect(() => {
    if (id) {
      // Fetch blog post data using the ID
      fetchBlogPost(id).then(setPost);
    }
  }, [id]);
  
  const fetchBlogPost = async (postId) => {
    // Simulate API call
    const response = await fetch(`/api/posts/${postId}`);
    return response.json();
  };
  
  if (!post) return <div>Loading...</div>;
  
  return (
    <div>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
      <button onClick={() => router.back()}>
        Back to Blog List
      </button>
    </div>
  );
}

export default BlogPost;
```

### Blog List with Navigation

```jsx showLineNumbers
// pages/blog/index.js
import { useRouter } from 'next/router';

function BlogList() {
  const router = useRouter();
  
  const blogPosts = [
    { id: 1, title: 'JavaScript Basics', slug: 'javascript-basics' },
    { id: 2, title: 'C Programming Tutorial', slug: 'c-programming-tutorial' },
    { id: 3, title: 'Next.js Navigation', slug: 'nextjs-navigation-dynamic-routing' }
  ];
  
  const navigateToPost = (postId) => {
    // Navigate to dynamic route with ID
    router.push(`/blog/${postId}`);
  };
  
  const navigateWithQuery = (postId, slug) => {
    // Navigate with additional query parameters
    router.push({
      pathname: `/blog/${postId}`,
      query: { slug: slug }
    });
  };
  
  return (
    <div>
      <h1>Blog Posts</h1>
      {blogPosts.map(post => (
        <div key={post.id} className="blog-card">
          <h3>{post.title}</h3>
          <button onClick={() => navigateToPost(post.id)}>
            Read More
          </button>
          <button onClick={() => navigateWithQuery(post.id, post.slug)}>
            Read with Slug
          </button>
        </div>
      ))}
    </div>
  );
}

export default BlogList;
```

## Advanced Navigation Patterns

Let's explore more sophisticated navigation patterns commonly used in blog applications:

### Navigation with State Preservation

```jsx showLineNumbers
import { useRouter } from 'next/router';
import { useState } from 'react';

function AdvancedNavigation() {
  const router = useRouter();
  const [searchTerm, setSearchTerm] = useState('');
  
  const navigateWithState = (postId) => {
    // Navigate while preserving current state in URL
    router.push({
      pathname: `/blog/${postId}`,
      query: { 
        returnTo: router.asPath,
        search: searchTerm 
      }
    });
  };
  
  const handleSearchAndNavigate = (postId) => {
    // Update URL with search parameters before navigation
    router.push({
      pathname: `/blog/${postId}`,
      query: { q: searchTerm }
    });
  };
  
  return (
    <div>
      <input 
        type="text" 
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
        placeholder="Search posts..."
      />
      <button onClick={() => navigateWithState(1)}>
        Go to Post 1 (with state)
      </button>
      <button onClick={() => handleSearchAndNavigate(2)}>
        Search and Go to Post 2
      </button>
    </div>
  );
}
```

### Conditional Navigation

```jsx showLineNumbers
import { useRouter } from 'next/router';

function ConditionalNavigation() {
  const router = useRouter();
  
  const handleSecureNavigation = async (postId) => {
    // Check authentication before navigation
    const isAuthenticated = await checkUserAuth();
    
    if (isAuthenticated) {
      router.push(`/blog/${postId}`);
    } else {
      // Redirect to login with return URL
      router.push({
        pathname: '/login',
        query: { returnTo: `/blog/${postId}` }
      });
    }
  };
  
  const checkUserAuth = async () => {
    // Simulate auth check
    return localStorage.getItem('token') !== null;
  };
  
  return (
    <div>
      <button onClick={() => handleSecureNavigation(1)}>
        Access Protected Post
      </button>
    </div>
  );
}
```

## Working with Multiple Parameters

For more complex routing scenarios, you might need to handle multiple parameters:

### Multiple Dynamic Segments

```jsx showLineNumbers
// pages/blog/[category]/[id].js
import { useRouter } from 'next/router';

function CategoryPost() {
  const router = useRouter();
  const { category, id } = router.query;
  
  const navigateToRelatedPost = (relatedId) => {
    // Navigate within the same category
    router.push(`/blog/${category}/${relatedId}`);
  };
  
  const navigateToCategory = () => {
    // Navigate to category page
    router.push(`/blog/${category}`);
  };
  
  return (
    <div>
      <h1>Post {id} in {category}</h1>
      <button onClick={navigateToCategory}>
        View All {category} Posts
      </button>
      <button onClick={() => navigateToRelatedPost(2)}>
        Related Post
      </button>
    </div>
  );
}

export default CategoryPost;
```

### Navigation Component with Multiple Routes

```jsx showLineNumbers
import { useRouter } from 'next/router';

function BlogNavigation() {
  const router = useRouter();
  
  const navigationRoutes = [
    { path: '/blog', label: 'All Posts' },
    { path: '/blog/javascript', label: 'JavaScript' },
    { path: '/blog/react', label: 'React' },
    { path: '/blog/nextjs', label: 'Next.js' }
  ];
  
  const handleNavigation = (path) => {
    router.push(path);
  };
  
  const isActiveRoute = (path) => {
    return router.pathname.startsWith(path);
  };
  
  return (
    <nav>
      {navigationRoutes.map(route => (
        <button 
          key={route.path}
          onClick={() => handleNavigation(route.path)}
          className={isActiveRoute(route.path) ? 'active' : ''}
        >
          {route.label}
        </button>
      ))}
    </nav>
  );
}
```

## Best Practices and Performance

Here are some important best practices for Next.js navigation:

### Prefetching and Performance

```jsx showLineNumbers
import Link from 'next/link';
import { useRouter } from 'next/router';

function OptimizedNavigation() {
  const router = useRouter();
  
  // Programmatic navigation with prefetching
  const handleOptimizedNavigation = async (postId) => {
    // Prefetch the route before navigation
    await router.prefetch(`/blog/${postId}`);
    router.push(`/blog/${postId}`);
  };
  
  return (
    <div>
      {/* Link component with automatic prefetching */}
      <Link href="/blog/1" prefetch={true}>
        <a>Go to Post 1 (Prefetched)</a>
      </Link>
      
      {/* Button with manual prefetching */}
      <button onClick={() => handleOptimizedNavigation(2)}>
        Go to Post 2 (Manual Prefetch)
      </button>
    </div>
  );
}
```

### Error Handling in Navigation

```jsx showLineNumbers
import { useRouter } from 'next/router';
import { useState } from 'react';

function SafeNavigation() {
  const router = useRouter();
  const [isNavigating, setIsNavigating] = useState(false);
  
  const handleSafeNavigation = async (postId) => {
    try {
      setIsNavigating(true);
      
      // Validate post exists before navigation
      const postExists = await checkPostExists(postId);
      
      if (postExists) {
        await router.push(`/blog/${postId}`);
      } else {
        // Handle non-existent post
        alert('Post not found!');
      }
    } catch (error) {
      console.error('Navigation error:', error);
      alert('Navigation failed. Please try again.');
    } finally {
      setIsNavigating(false);
    }
  };
  
  const checkPostExists = async (postId) => {
    // Simulate API call to check if post exists
    const response = await fetch(`/api/posts/${postId}/exists`);
    return response.ok;
  };
  
  return (
    <div>
      <button 
        onClick={() => handleSafeNavigation(1)}
        disabled={isNavigating}
      >
        {isNavigating ? 'Navigating...' : 'Go to Post 1'}
      </button>
    </div>
  );
}
```

## Complete Example: Blog Application

Here's a complete example combining all the concepts:

```jsx showLineNumbers
// components/BlogApp.js
import { useRouter } from 'next/router';
import { useState, useEffect } from 'react';

function BlogApp() {
  const router = useRouter();
  const [posts, setPosts] = useState([]);
  const [loading, setLoading] = useState(true);
  
  useEffect(() => {
    fetchPosts();
  }, []);
  
  const fetchPosts = async () => {
    try {
      const response = await fetch('/api/posts');
      const data = await response.json();
      setPosts(data);
    } catch (error) {
      console.error('Error fetching posts:', error);
    } finally {
      setLoading(false);
    }
  };
  
  const navigateToPost = (post) => {
    router.push({
      pathname: `/blog/${post.id}`,
      query: { slug: post.slug }
    });
  };
  
  const navigateToCategory = (category) => {
    router.push(`/blog/category/${category}`);
  };
  
  if (loading) return <div>Loading posts...</div>;
  
  return (
    <div className="blog-app">
      <h1>My Blog</h1>
      
      <div className="posts-grid">
        {posts.map(post => (
          <div key={post.id} className="post-card">
            <img src={post.image} alt={post.title} />
            <h3>{post.title}</h3>
            <p>{post.description}</p>
            <div className="post-meta">
              <span>By {post.author}</span>
              <span>{post.date}</span>
            </div>
            <div className="post-actions">
              <button onClick={() => navigateToPost(post)}>
                Read More
              </button>
              <button onClick={() => navigateToCategory(post.category)}>
                View Category
              </button>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}

export default BlogApp;
```

## Conclusion

You've now mastered the essentials of Next.js navigation! From basic page transitions to complex dynamic routing with multiple parameters, you have all the tools needed to build sophisticated navigation systems in your blog application.

Key takeaways:
- Use `useRouter` for programmatic navigation
- Implement dynamic routing with `[id]` syntax
- Handle multiple parameters and query strings
- Apply best practices for performance and error handling
- Build user-friendly navigation experiences

Keep experimenting with different navigation patterns and remember to always consider user experience and performance when implementing navigation in your applications.

Happy coding!