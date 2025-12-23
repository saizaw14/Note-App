<template>
  <div class="note-card">
    <div class="note-header">
      <h3>{{ note.title }}</h3>
      <div class="note-actions">
        <button @click="$emit('edit', note)" class="btn-icon edit" title="Edit">
          ✏️
        </button>
        <button @click="handleDelete" class="btn-icon delete" title="Delete">
          🗑️
        </button>
      </div>
    </div>
    <p class="note-content">{{ note.content }}</p>
    <div class="note-footer">
      <small>Updated: {{ formatDate(note.updated_at) }}</small>
    </div>
  </div>
</template>

<script>
export default {
  name: 'NoteCard',
  props: {
    note: {
      type: Object,
      required: true
    }
  },
  methods: {
    handleDelete() {
      if (confirm(`Are you sure you want to delete "${this.note.title}"?`)) {
        this.$emit('delete', this.note.id);
      }
    },
    formatDate(date) {
      return new Date(date).toLocaleDateString('en-US', {
        year: 'numeric',
        month: 'short',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit'
      });
    }
  }
};
</script>

<style scoped>
.note-card {
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: all 0.3s;
  animation: fadeIn 0.5s;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.note-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.15);
}

.note-header {
  display: flex;
  justify-content: space-between;
  align-items: start;
  margin-bottom: 1rem;
}

.note-header h3 {
  color: #333;
  font-size: 1.25rem;
  margin: 0;
  flex: 1;
}

.note-actions {
  display: flex;
  gap: 0.5rem;
}

.btn-icon {
  background: none;
  border: none;
  font-size: 1.2rem;
  cursor: pointer;
  padding: 0.25rem;
  border-radius: 4px;
  transition: all 0.3s;
}

.btn-icon:hover {
  background: #f0f0f0;
  transform: scale(1.1);
}

.note-content {
  color: #666;
  line-height: 1.6;
  margin-bottom: 1rem;
  white-space: pre-wrap;
}

.note-footer {
  color: #999;
  font-size: 0.85rem;
  border-top: 1px solid #f0f0f0;
  padding-top: 0.75rem;
}
</style>


