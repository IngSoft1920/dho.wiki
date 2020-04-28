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
          "id_reserva":Int
          "num_personas":Int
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
//Faltaría recibir la capacidad de las habitaciones

- @GetMapping(/reservas)
  - Recibimos:

        {
          "id_cliente": Integer //Entendemos que para nosotros coincide "id_usuario" con el id_cliente que manejamos con CM
         }

  - Enviamos:
//un cliente puede tener distintas estancias,(lo que vosotros llamas id_reserva), ya que un mismo cliente puede tener   reserva en distintos hoteles
//por ello, os pasamos los campos que pedis de todas sus estancias, con ellas decidis mas adelante, cual es la estancia de la que se trata en otras 
//peticiones

        {

         "id_estancia_lista": Integer[],
         "num_hab_lista": Integer,
         "fecha_Inicio_Lista": String[],
         "fecha_Fin_Lista": String[],
         "nombre_hotel_Lista":String[],
         "is_check_in": Boolean ¿Este campo, que quiere decir, si se ha hecho el check_in de la habitacion?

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


- @PostMapping(/serviciosHoras)
 - Recibimos:

        {
         "id_servicioHotel":Int //se consigue de los identificadores que os hemos enviado, no utilizamos el nombre pq  podrian llamarse igual

        }

 - Enviamos:

        {

         "horasDisponibles":String[] en el que el formato es hh:mm 

         "disponibilidadHora":int[], devuelve la disponibilidad que hay en esa hora

        //Hemos dicho que de momento no queriais la disponibilidad, no cojais el campo si no lo necesitais, pero 
        //como es algo que vais a acabar necesitando ya os lo pasamos
        
             EJEMPLO:
             {
              "horasDisponibles":                                                                                             ["11:00","12:00","13:00","14:00","15:00","16:00","17:00","18:00","19:00"],"disponibilidadHora":[100,100,100,100,100,100,100,100,100]
              }

         }

- @PostMapping(/serviciosReservados)
 - Recibimos el id del cliente y el id de estancia:

         {
          "id_cliente": Integer,
          "id_estancia": Integer
         }

 - Enviamos:

         {
          "fecha":String[]
          "nombreServicio":String[]
         }
       //un cliente, tendreis todos los servicios reservados en los distintos hoteles, estas estancias os las hemos pasado  en el

- @PostMapping("/recibirServicio")
//Esta API va a ser para culaquier servicio que no incluya el de restaurante(ya sea enviar comida a la habitacion o reservarMesa)
/*Vamos a generar tantas reservas del servicio como el num_perosnas, todas asociadas al mismo cliente y estancia, en un futuro se podra cambiar si se desea*/

 - Recibimos:

           {
           "id_servicioHotel":int
           "fecha": String FORMATO: YYYY-MM-DD
          "hora": String FORMATO: HH:MM
          "hora_salida": String FORMATO: HH:MM
          "cliente_id":int
          "id_reserva":Int
          "num_personas":Int
            }


- @PostMapping(/informarIncidencia)
  - Recibimos:

              {
               "asunto": String, FORMATO: LIMPIEZA o MANTENIMIENTO
               "descripccion": String
               "id_hotel":int //si no teneis esta info avisarlo y lo cambiariamos por el nombre
               "fecha": String 
               "hora": String  FORMATO: HH:MM
               "lugar": String  FORMATO: De momento las incidencia solo se pueden dar en habitaciones asique el formato sera: "H"+num_habitacion ,EJEMPLO: "H49"
             }


- @PostMapping("/recibirReserva"): Recibir datos de una reserva
 - Recibimos:

         {
          "reserva_id"
          "fecha_entrada"
          "fecha_salida"
          "importe"
          "cliente_id"
          "numero_acompanantes"
          "hotel_id"
          "tipo_hab_id"
         }
- Y luego una API para recibir los datos que haya del cliente:
  - Enviamos:

        {
         "reserva_id":Int
        }

  - Recibimos:

         {
         "cliente_id"
          "nombre"
          "apellidos"
          "DNI"
          "email"
          "password"
          "nacionalidad"
           "telefono"
          }
* @PostMapping(7000/pasarServicios) pasar servicios a media noche
   * Enviamos: (por ejemplo)
>                {"servicios_id":[115,116,117,119],
>                "reserva_id":[108,4,4,4],                                                                
>                "id_ServicioHotel":[3,3,4,3],
>                "cliente_id":[99,99,99,99],
>                "lugar":["restaurante","restaurante","piscina","restaurante"],
>                "hora":["16:00:00","17:00:00","18:00:00","20:00:00"],
>                "tipo_servicio":["mesa","mesa","normal","mesa"],
>                "precio":[23,20,5,25]}

* @PostMapping("/eliminarHotel/{hotel_id}") API para eliminar hotel

* @PostMapping("/pasarEstanciasCheckOutCliente/{id_cliente}") pasar estancias con checkout de un cliente 
   * Enviamos (por ejemplo)
>                  {"reserva_id":[103,104,108],
>                  "hotel":["New York","New York","New York"],
>                  "habitacion_id":[103,104,702],
>                  "fecha_inicio":["2020-04-24","2020-04-24","2020-04-20"],
>                  "fecha_fin":["2020-05-07","2020-05-01","2020-05-24"],
>                  "importe":[100,100,300]}

