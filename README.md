# ft_malloc — Allocateur Mémoire Dynamique en C

Réimplémentation complète des fonctions d'allocation dynamique `malloc`, `free` et `realloc` sans appel à la `libc`, en dialoguant directement avec le noyau Linux.

### Architecture mémoire
- **Appels système noyau :** allocation et libération de plages mémoire via `mmap` et `munmap`.
- **Stratégie par zones :**
  - `TINY` : blocs de petite taille regroupés dans une zone pré-allouée de plusieurs pages mémoire.
  - `SMALL` : blocs de taille intermédiaire regroupés dans une zone dédiée.
  - `LARGE` : allocations volumineuses mappées individuellement.
- **Optimisation :** alignement strict sur 16 octets, fusion des blocs adjacents libres (*coalescing*) pour limiter la fragmentation du tas et fonction de diagnostic `show_alloc_mem()`.

### Compilation

```bash
make        # Génère la bibliothèque partagée libft_malloc.so
```

### Stack
<kbd>C</kbd> <kbd>mmap / munmap</kbd> <kbd>Gestion Heap</kbd> <kbd>Syscalls Linux</kbd> <kbd>Makefile</kbd>
