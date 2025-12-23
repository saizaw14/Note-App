<template>
  <div id="app">
    <header class="app-header">
      <h1>📂 Note Manager</h1>
      <p>Manage your notes efficiently</p>
    </header>

    <main class="container">
      <!-- Note Form -->
      <NoteForm
        :note="currentNote"
        :editMode="editMode"
        @submit="handleSubmit"
        @cancel="cancelEdit"
      />

      <!-- Notes Grid -->
      <div class="notes-section">
        <div class="section-header">
          <h2>Your Notes ({{ notes.length }})</h2>
        </div>
        
        <div v-if="loading" class="loading">Loading notes...</div>
        
        <div v-else-if="notes.length === 0" class="empty-state">
          <p>📝 No notes yet. Create your first note above!</p>
        </div>
        
        <div v-else class="notes-grid">
          <NoteCard
            v-for="note in notes"
            :key="note.id"
            :note="note"
            @edit="editNote"
            @delete="deleteNote"
          />
        </div>
      </div>
    </main>
  </div>
</template>

<script>
import axios from 'axios';
import NoteForm from './components/NoteForm.vue';
import NoteCard from './components/NoteCard.vue';

const API_URL = 'http://localhost:3000/api/notes';

export default {
  name: 'App',
  components: {
    NoteForm,
    NoteCard
  },
  data() {
    return {
      notes: [],
      currentNote: { title: '', content: '' },
      editMode: false,
      loading: false
    };
  },
  async created() {
    await this.fetchNotes();
  },
  methods: {
    async fetchNotes() {
      this.loading = true;
      try {
        const response = await axios.get(API_URL);
        this.notes = response.data.notes;
      } catch (error) {
        console.error('Error fetching notes:', error);
        alert('Failed to fetch notes. Make sure the backend is running!');
      } finally {
        this.loading = false;
      }
    },
    
    async handleSubmit(note) {
      try {
        if (this.editMode) {
          await axios.put(`${API_URL}/${this.currentNote.id}`, note);
          alert('Note updated successfully!');
        } else {
          await axios.post(API_URL, note);
          alert('Note created successfully!');
        }
        await this.fetchNotes();
        this.cancelEdit();
      } catch (error) {
        console.error('Error saving note:', error);
      }
    },
    
    editNote(note) {
      this.currentNote = { ...note };
      this.editMode = true;
      window.scrollTo({ top: 0, behavior: 'smooth' });
    },
    
    async deleteNote(id) {
      try {
        await axios.delete(`${API_URL}/${id}`);
        alert('Note deleted successfully!');
        await this.fetchNotes();
      } catch (error) {
        console.error('Error deleting note:', error);
        alert('Failed to delete note!');
      }
    },
    
    cancelEdit() {
      this.currentNote = { title: '', content: '' };
      this.editMode = false;
    }
  }
};
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
}

#app {
  min-height: 100vh;
  padding-bottom: 2rem;
}

.app-header {
  text-align: center;
  padding: 3rem 1rem;
  color: white;
}

.app-header h1 {
  font-size: 3rem;
  margin-bottom: 0.5rem;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}

.app-header p {
  font-size: 1.2rem;
  opacity: 0.9;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

.notes-section {
  margin-top: 2rem;
}

.section-header {
  margin-bottom: 1.5rem;
}

.section-header h2 {
  color: white;
  font-size: 1.75rem;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.2);
}

.loading,
.empty-state {
  text-align: center;
  padding: 3rem;
  background: white;
  border-radius: 12px;
  color: #666;
  font-size: 1.1rem;
}

.notes-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
}

@media (max-width: 768px) {
  .app-header h1 {
    font-size: 2rem;
  }
  
  .notes-grid {
    grid-template-columns: 1fr;
  }
}
</style>