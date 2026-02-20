<template>
  <div class="flex h-screen bg-gray-100 font-sans">
    <div class="w-64 bg-indigo-900 text-white p-4">
      <h1 class="text-xl font-bold mb-8">Sociomile CRM</h1>
      <nav>
        <div class="p-2 bg-indigo-800 rounded mb-2">Conversations</div>
        <div class="p-2 hover:bg-indigo-700 rounded cursor-pointer">Tickets</div>
      </nav>
    </div>

    <div class="w-1/3 bg-white border-r overflow-y-auto">
      <div class="p-4 border-b flex justify-between items-center">
        <h2 class="font-semibold text-lg">Inbox</h2>
        <button @click="fetchConversations" class="text-indigo-600 text-sm">Refresh</button>
      </div>
      
      <div v-for="conv in conversations" :key="conv.ID" 
           @click="selectConversation(conv)"
           :class="['p-4 border-b cursor-pointer hover:bg-gray-50', selectedId === conv.ID ? 'bg-indigo-50 border-l-4 border-indigo-500' : '']">
        <div class="flex justify-between mb-1">
          <span class="font-medium text-sm text-gray-900">{{ conv.CustomerID }}</span>
          <span class="text-xs text-gray-500">{{ conv.Status }}</span>
        </div>
        <p class="text-xs text-gray-500 truncate">Tap to see details...</p>
      </div>
    </div>

    <div class="flex-1 flex flex-col bg-gray-50">
      <div v-if="selectedId" class="flex-1 flex flex-col">
        <div class="p-4 bg-white border-b flex justify-between items-center">
          <h3 class="font-bold">Chat with {{ selectedId }}</h3>
          <button @click="showEscalateModal = true" class="bg-orange-500 text-white px-3 py-1 rounded text-sm hover:bg-orange-600">
            Escalate to Ticket
          </button>
        </div>
        
        <div class="flex-1 p-4 overflow-y-auto space-y-4">
          <div class="bg-indigo-100 p-3 rounded-lg max-w-xs">Halo, bisa bantu saya?</div>
          <div class="bg-white p-3 rounded-lg max-w-xs self-end shadow-sm">Tentu, ada yang bisa dibantu?</div>
        </div>
      </div>
      
      <div v-else class="flex-1 flex items-center justify-center text-gray-400">
        Select a conversation to start
      </div>
    </div>
  </div>
  <div v-if="showEscalateModal" class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center p-4 z-50">
  <div class="bg-white rounded-lg p-6 w-full max-w-md">
    <h3 class="text-xl font-bold mb-4">Escalate to Ticket</h3>
    <div class="space-y-4">
      <div>
        <label class="block text-sm font-medium mb-1">Title</label>
        <input v-model="ticketForm.title" type="text" class="w-full border rounded p-2" placeholder="e.g. Server Issue">
      </div>
      <div>
        <label class="block text-sm font-medium mb-1">Priority</label>
        <select v-model="ticketForm.priority" class="w-full border rounded p-2">
          <option value="low">Low</option>
          <option value="medium">Medium</option>
          <option value="high">High</option>
        </select>
      </div>
      <div>
        <label class="block text-sm font-medium mb-1">Description</label>
        <textarea v-model="ticketForm.description" class="w-full border rounded p-2" rows="3"></textarea>
      </div>
    </div>
    <div class="mt-6 flex justify-end space-x-3">
      <button @click="showEscalateModal = false" class="px-4 py-2 text-gray-600">Cancel</button>
      <button @click="submitEscalate" class="px-4 py-2 bg-indigo-600 text-white rounded hover:bg-indigo-700">Submit</button>
    </div>
  </div>
</div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import api from '../utils/api';
import { useRouter } from 'vue-router'
const router = useRouter()

const conversations = ref([]);
const selectedId = ref(null);

const logout = () => {
  localStorage.removeItem('token')
  router.push('/login')
}

const fetchConversations = async () => {
  try {
    const res = await api.get('/api/conversations');
    conversations.ref = res.data;
  } catch (err) {
    console.error("Failed to fetch", err);
  }
};

const selectConversation = (conv) => {
  selectedId.value = conv.ID;
};

onMounted(fetchConversations);

const showEscalateModal = ref(false);
const ticketForm = ref({
  title: '',
  description: '',
  priority: 'medium'
});

const submitEscalate = async () => {
  try {
    const payload = {
      conversation_id: selectedId.value,
      ...ticketForm.value
    };
    
    await api.post('/tickets/escalate', payload);
    alert('Ticket successfully created!');
    showEscalateModal.value = false;
    
    // Reset form
    ticketForm.value = { title: '', description: '', priority: 'medium' };
    fetchConversations(); // Refresh list status
  } catch (err) {
    alert('Failed to escalate: ' + (err.response?.data?.message || err.message));
  }
};
</script>