<template>
    <div class="container w-100 p-5">
    <div class="table-responsive mt-5 rounded-table-container">
      <table class="table  align-middle ">
        <thead class="cabecera text-start">
          <tr>
            <th class="ps-5" scope="col">id</th>
            <th scope="col">Nombre</th>
            <th scope="col">Descripción</th>
          </tr>
        </thead>
        <tbody class="table-group-divider text-start">
          <tr v-for="(personaje,idx) in personajes" :key="personaje.id">
            <th class="ps-5" scope="row"> {{ idx+1 }}</th>
            <td> {{ personaje.nombre }}</td>
            <td class="text-start"> {{ personaje.descripcion }}</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</template>

<script>
export default {
    name: 'PersonajesFicticiosComponent',
    data() {
        return {
                    "personajes": [
                        {
                            "id": "1",
                            "nombre": "pikachu",
                            "descripcion": "descripción de pikachu"
                        },
                        {
                            "id": "2",
                            "nombre": "kakuna",
                            "descripcion": "descripción de kakuna"
                        },
                        {
                            "id": "3",
                            "nombre": "beedrill",
                            "descripcion": "descripción de beedrill"
                        },
                        {
                            "id": "4",
                            "nombre": "metapod",
                            "descripcion": "descripción de metapod"
                        },
                        {
                            "id": "5",
                            "nombre": "rattata",
                            "descripcion": "descripción de rattata"
                        }
                    ]
                }
            
        }
    
}
</script>

<style lang="css" scoped>
:deep(table) {
  table-layout: fixed;
  width: 100%;
}
:deep(thead.cabecera th) {
  background-color: #dddddd;
  color: #333 ;
  font-weight: 600;
}
:deep(tbody th){
   background-color: #fafafa;
   color: #333 ;
   font-weight: normal;
}
:deep(tbody td){
   background-color: #fafafa;
}

:deep(tbody){
  background-color: #fafafa;
}

:deep(.rounded-table-container) {
  overflow: hidden;               
  border-radius: 12px;            
  border: 1px solid #dee2e6;      
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.27); 
  background-color: #fafafa;
}
</style>