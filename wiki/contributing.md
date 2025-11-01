# Contributing to the Chewy Decimal System

Thank you for your interest in improving the Chewy Decimal System! This guide will help you contribute effectively.

## Ways to Contribute

### 1. Propose New Categories

If you've noticed a product type that doesn't fit well in the existing taxonomy, you can propose a new category.

**Steps:**
1. Check the [Taxonomy Guide](taxonomy-guide.md) to ensure it doesn't already exist
2. Open a GitHub Issue using the "New Category Proposal" template
3. Provide details about the category and where it should fit
4. Community discussion will help refine the proposal
5. If approved, submit a pull request with the changes

### 2. Refine Existing Categories

Sometimes categories need better names, descriptions, or reorganization.

**Steps:**
1. Open a GitHub Issue describing the improvement
2. Explain why the change would be beneficial
3. Propose specific changes to category names or numbers
4. Discuss with the community
5. Submit a pull request with the approved changes

### 3. Document Store-Specific Adaptations

Different stores may need slight variations of the taxonomy.

**Steps:**
1. Create a new markdown file in `/wiki/stores/`
2. Document how your local store adapts the system
3. Include store name, location, and specific mappings
4. Submit a pull request

### 4. Improve Wiki Documentation

Help make the wiki clearer and more useful.

**Steps:**
1. Fork the repository
2. Edit markdown files in the `/wiki/` directory
3. Submit a pull request with your improvements

## Pull Request Process

### For Taxonomy Changes

When proposing changes to the actual taxonomy (the classification system):

1. **Fork the Repository**
   ```bash
   git clone https://github.com/YOUR-USERNAME/chewey-decimal-system.git
   cd chewey-decimal-system
   ```

2. **Create a Feature Branch**
   ```bash
   git checkout -b taxonomy/your-category-name
   ```

3. **Make Your Changes**
   - Update `index.html` if adding/changing categories in the main site
   - Update `/wiki/taxonomy-guide.md` with full documentation
   - Add examples and justification

4. **Commit Your Changes**
   ```bash
   git add .
   git commit -m "Add category XXX for [product type]"
   ```

5. **Push and Create Pull Request**
   ```bash
   git push origin taxonomy/your-category-name
   ```
   Then create a PR on GitHub

### For Wiki Documentation

1. **Fork and Clone** (as above)

2. **Create a Branch**
   ```bash
   git checkout -b docs/your-improvement
   ```

3. **Edit Markdown Files**
   - All wiki files are in `/wiki/`
   - Use standard markdown formatting
   - Add links to related pages

4. **Commit and Push**
   ```bash
   git add wiki/
   git commit -m "Improve documentation for X"
   git push origin docs/your-improvement
   ```

## Taxonomy Proposal Template

When proposing a new category, include:

### Category Information
- **Proposed Code**: (e.g., 145)
- **Category Name**: (e.g., "Spices & Seasonings")
- **Parent Category**: (e.g., 140 - Baking & Bulk Items)

### Justification
- Why this category is needed
- What products would be included
- Why existing categories don't work

### Examples
- List 3-5 example products that would go in this category

### Store Observations
- Have you seen products like this in stores?
- How are they currently organized?

## Community Guidelines

### Be Respectful
- Everyone's input is valuable
- Constructive feedback only
- Remember we're all trying to make grocery shopping better

### Be Specific
- Provide concrete examples
- Explain your reasoning
- Link to relevant issues or discussions

### Be Patient
- Community review takes time
- Be open to feedback and iteration
- Not every proposal will be accepted, and that's okay

## Questions?

- **GitHub Issues**: For proposals and discussions
- **GitHub Discussions**: For general questions and ideas
- **Pull Requests**: For concrete changes ready for review

## Recognition

Contributors will be recognized in:
- The project README
- Release notes when their changes are merged
- The community contributors page (coming soon!)

Thank you for helping make the Chewy Decimal System better for everyone!
