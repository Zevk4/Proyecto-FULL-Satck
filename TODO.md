# Refactor Category to Numeric ID

## Tasks
- [x] Modify Category.java: Add @Column(unique = true, nullable = false) to title field and update schema description
- [x] Modify CategoryRepository.java: Change JpaRepository to <Category, Long> and add deleteByTitle method
- [ ] Modify CategoryService.java: Update methods to use findByTitle, existsByTitle, deleteByTitle instead of findById, existsById, deleteById
