<script lang="ts">
  import { goto } from "$app/navigation";

  $effect(() => {
    goto("/admin/menu");
  });
</script>

<p class="redirect-msg">Membuka manajemen menu...</p>
