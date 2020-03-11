- @GetMapping("/getHabitacion/{id_cliente}") 
  - Enviamos:

        {
           "id_habitacion": int
           "id_hotel": int 
           "tipo_habitacion":String
        }
  - Recibimos: 

        {
            "id_cliente":int
        }



- @GetMapping(/serviciosDisponibles)
  - Recibimos:
      
        {
           "nombre_hotel": String
        }  
  - Devolvemos:

        {
          "servicios_disponibles_id": Int[]
          "servicios_disponibles_nombre": String[]
        }

- @GetMapping("/getTarea/{id_empleado}");
   - Recibimos:

         {
           "id_empleado": int
         }

   - Devolvemos:

         {
            "tarea_id": Int
            "descripcion": String
            "horaInico": Time                                                                                                   
            "horaFin": Time
            "dia": Date
          }


- @PostMapping("/recibirTarea") 

   - Pedimos:

         {
          "id_empleado":int 
          "tipo_tarea":String
          "lugar": String
         }
    
  - Recibimos: 

        {
          "incidencia_id"
        }

- @PostMapping("/recibirServicio") 
  - Pedimos:

        { 
          "lugar":String 
          "id_servicioHotel":int
          "fecha": Date
          "hora": Time
          "cliente_id":int
          (Segun sea del restaurante o no, nos mandaran) 
          "platos":String; String 
          "items":Strings
        }

- @PostMapping("/recibirHotel"):
  - Recibimos:

        {
          "id":int
          "nombre":String
          "descripcion": String
          "estrellas": int
          "continente":String
          "pais":String
          "ciudad":String
          "habitaciones":[{ "id":int, "nombre":String, "num_disponibles":int}]
          "categorias":[{"id":int, "nombre":String}]
          "servicios": [{"id":int, "nombre":String, "precio":double, "unidad":String"}]                                                                            
        }

@GetMapping("/getServiciosHotel") 
-edido:nada devuelto:obj.add("id_ServiciosHotel", id_ServiciosHotel);obj.add("DisponibilidaTotal", DisponibilidaTotal);son dos listas que devuelven los id_servicios y su disponibilidad respectivamente (tb vamos a devolver una lista con horas de inicio y otra con horas de fin pero tenemos que mejorarlo porq lo tenemos guardado como Time)
***

***
