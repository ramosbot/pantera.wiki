Welcome to the pantera wiki!
# ! / usr / bin / env python3
registro de importação
desde o tempo de importação de sono
importar rastreamento
sistema de importação
da html import escape

da importação de telegramas Emoji, ParseMode, TelegramError, Update
de telegram.ext import Updater, MessageHandler, CommandHandler, Filtros
de telegram.ext.dispatcher import run_async
de telegram.contrib.botan import Botan

importa python3pickledb como pickledb

# Configuração
BOTNAME  =  ' @CASSYbot '
TOKEN  =  ' 429879331:AAEE9gynBhlApOuw3EJDsGufnNCvVdJi1TQ '
BOTAN_TOKEN  =  ' BOTANTOKEN '

help_text =  ' Congratula-se com todos que entram em um bate-papo de grupo que este bot é um ' \
            ' parte de. Por padrão, apenas a pessoa que convidou o bot para ' \
            ' o grupo pode alterar as configurações. \ n Comandos: \ n \ n ' \
            ' / bem-vindo - Definir mensagem de boas-vindas \ n ' \
            ' / adeus - Defina adeus mensagem \ n ' \
            ' / disable \\ _goodbye - Desative a mensagem adeus \ n ' \
            ' / lock - Apenas a pessoa que convidou o bot pode mudar mensagens \ n ' \
            ' / desbloquear - Todos podem mudar mensagens \ n ' \
            ' / quiet - Desativar "Desculpe, apenas a pessoa que ..." ' \
            ' & help messages \ n ' \
            ' / inquieto - Habilite "Desculpe, apenas a pessoa que ..." ' \
            ' & help messages \ n \ n ' \
            ' Você pode usar _ $ username_ e _ $ title_ como espaços reservados ao configurar ' \
            ' mensagens. [Formatação HTML] ' \
            ' (https://core.telegram.org/bots/api#formatting-options) ' \
            ' também é suportado. \ n ' \
            ' Por favor [avalie-me] (http://storebot.me/bot/jh0ker_welcomebot) :) '
'' '
Criar objeto de banco de dados
Esquema de banco de dados:
<chat_id> -> mensagem de boas-vindas
<chat_id> _bye -> adeus mensagem
<chat_id> _adm -> id de usuário do usuário que convidou o bot
<chat_id> _lck -> boolean se o bot estiver bloqueado ou desbloqueado
<chat_id> _quiet -> booleano se o bot estiver acalmado
chats -> lista de IDs de chat onde o bot recebeu mensagens em.
'' '
# Criar objeto de banco de dados
db = pickledb.load ( ' bot.db ' , True )

se  não db.get ( ' chats ' ):
    db.set ( ' chats ' , [])

# Configurar o registro
root = logging.getLogger ()
root.setLevel (logging INFO )

logging.basicConfig ( level = logging. INFO ,
                    format = ' % (asctime) s - % (nome) s - % (levelname) s - % (mensagem) s ' )

logger = logging.getLogger ( __name__ )


@run_async
def  send_async ( bot , * args , ** kwargs ):
    bot.sendMessage ( * args, ** kwargs) ;


 verificação de defeito ( bot , update , override_lock = None ):
    "" "
    Execute algumas verificações na atualização. Se as verificações tiverem sido bem sucedidas, retorna True,
    else envia uma mensagem de erro para o bate-papo e retorna False.
    "" "

    chat_id = update.message.chat_id
    chat_str =  str (chat_id)

    se chat_id >  0 :
        send_async (bot, chat_id = chat_id,
                   text = ' Por favor, adicione-me a um grupo primeiro! ' )
        retornar  False

    locked = override_lock se override_lock não for  None \ 
        else db.get (chat_str +  ' _lck ' )

    se bloqueado e db.get (chat_str +  ' _adm ' ) ! = update.message.from_user.id:
        se  não db.get (chat_str +  ' _quiet ' ):
            send_async (bot, chat_id = chat_id, text = ' Desculpe, apenas a pessoa que '
                                                  ' me convidou pode fazer isso. ' )
        retornar  False

    retornar  verdadeiro


# Bem-vindo a um usuário no chat
def  welcome ( bot , update ):
    "" " Congratula-se com um usuário no bate-papo " ""

    message = update.message
    chat_id = message.chat.id
    logger.info ( ' % s juntou-se ao bate-papo % d ( % s ) '
                 % (escape (message.new_chat_member.first_name),
                    chat_id,
                    escape (message.chat.title)))

    # Puxe a mensagem personalizada para este bate-papo a partir do banco de dados
    text = db.get ( str (chat_id))

    # Use a mensagem padrão se não houver nenhum conjunto personalizado
    se o texto for  Nenhum :
        text =  ' Olá $ username! Bem-vindo ao $ título % s ' \
                  % Emoji. GRINNING_FACE_WITH_SMILING_EYES

    # Substitua os espaços reservados e envie mensagem
    text = text.replace ( ' $ username ' ,
                        message.new_chat_member.first_name) \
        .replace ( ' $ title ' , message.chat.title)
    send_async (bot, chat_id = chat_id, text = text, parse_mode = ParseMode. HTML )


# Bem-vindo a um usuário no chat
def  adeus ( bot , atualização ):
    "" " Envia adeus mensagem quando um usuário deixou o bate-papo " ""

    message = update.message
    chat_id = message.chat.id
    logger.info ( ' % s bate-papo esquerdo % d ( % s ) '
                 % (escape (message.left_chat_member.first_name),
                    chat_id,
                    escape (message.chat.title)))

    # Puxe a mensagem personalizada para este bate-papo a partir do banco de dados
    text = db.get ( str (chat_id) +  ' _bye ' )

    # Adeus foi desativado
    se o texto for  False :
        Retorna

    # Use a mensagem padrão se não houver nenhum conjunto personalizado
    se o texto for  Nenhum :
        text =  ' Goodbye, $ username! '

    # Substitua os espaços reservados e envie mensagem
    text = text.replace ( ' $ username ' ,
                        message.left_chat_member.first_name) \
        .replace ( ' $ title ' , message.chat.title)
    send_async (bot, chat_id = chat_id, text = text, parse_mode = ParseMode. HTML )


# Introduza o bot para um bate-papo, foi adicionado a
def  introduzir ( bot , atualização ):
    "" "
    Introduz o bot para um bate-papo, foi adicionado e salva o id do usuário do
    usuário que nos convidou.
    "" "

    chat_id = update.message.chat.id
    convidado = update.message.from_user.id

    logger.info ( ' Convidado por % s para conversar % d ( % s ) '
                % (convidado, chat_id, update.message.chat.title))

    db.set ( str (chat_id) +  ' _adm ' , convidado)
    db.set ( str (chat_id) +  ' _lck ' , True )

    text =  ' Hello % s ! Agora vou cumprimentar quem se junta a este bate-papo com um ' \
           ' linda mensagem % s  \ n Verifique o comando / help para mais informações! ' \
           % (update.message.chat.title,
              Emoji. GRINNING_FACE_WITH_SMILING_EYES )
    send_async (bot, chat_id = chat_id, texto = texto)


# Imprimir texto de ajuda
Def  help ( bot , atualização ):
    "" " Imprime texto de ajuda " ""

    chat_id = update.message.chat.id
    chat_str =  str (chat_id)
    se ( não db.get (chat_str +  ' _quiet ' ) ou db.get (chat_str +  ' _adm ' ) ==
            update.message.from_user.id):
        send_async (bot, chat_id = chat_id,
                   text = help_text,
                   parse_mode = ParseMode. MARKDOWN ,
                   disable_web_page_preview = True )


# Definir mensagem personalizada
def  set_welcome ( bot , update , args ):
    "" " Configura mensagem de boas-vindas personalizada " ""

    chat_id = update.message.chat.id

    # Verifique privilégios de administrador e contexto de grupo
    se  não verificar (bot, atualização):
        Retorna

    # Divida a mensagem em palavras e remova as menções do bot
    mensagem =  '  ' .join (args)

    # Apenas continue se há uma mensagem
    se  não mensagem:
        send_async (bot, chat_id = chat_id,
                   text = ' Você também precisa enviar uma mensagem! Por exemplo: \ n '
                        ' <code> / bem-vindo Olá $ nome de usuário, bem-vindo ao '
                        ' $ title! </ code> ' ,
                   parse_mode = ParseMode. HTML )
        Retorna

    # Coloque a mensagem no banco de dados
    db.set ( str (chat_id), mensagem)

    send_async (bot, chat_id = chat_id, text = ' Got it! ' )


# Definir mensagem personalizada
def  set_goodbye ( bot , update , args ):
    "" " Activa e define a mensagem de adeus personalizada " ""

    chat_id = update.message.chat.id

    # Verifique privilégios de administrador e contexto de grupo
    se  não verificar (bot, atualização):
        Retorna

    # Divida a mensagem em palavras e remova as menções do bot
    mensagem =  '  ' .join (args)

    # Apenas continue se há uma mensagem
    se  não mensagem:
        send_async (bot, chat_id = chat_id,
                   text = ' Você também precisa enviar uma mensagem! Por exemplo: \ n '
                        ' <code> / goodbye Goodbye, $ username! </ code> ' ,
                   parse_mode = ParseMode. HTML )
        Retorna

    # Coloque a mensagem no banco de dados
    db.set ( str (chat_id) +  ' _bye ' , mensagem)

    send_async (bot, chat_id = chat_id, text = ' Got it! ' )


def  disable_goodbye ( bot , update ):
    "" " Desativa a mensagem de adeus " ""

    chat_id = update.message.chat.id

    # Verifique privilégios de administrador e contexto de grupo
    se  não verificar (bot, atualização):
        Retorna

    # Desativar adeus mensagem
    db.set ( str (chat_id) +  ' _bye ' , False )

    send_async (bot, chat_id = chat_id, text = ' Got it! ' )


def  lock ( bot , atualização ):
    "" " Bloqueia o bate-papo, então somente o convidado pode alterar as configurações " ""

    chat_id = update.message.chat.id

    # Verifique privilégios de administrador e contexto de grupo
    se  não verificar (bot, update, override_lock = True ):
        Retorna

    # Bloqueie o bot para este bate-papo
    db.set ( str (chat_id) +  ' _lck ' , True )

    send_async (bot, chat_id = chat_id, text = ' Got it! ' )


definição  silenciosa ( bot , atualização ):
    "" " Acelera o bate-papo, então nenhuma mensagem de erro será enviada " ""

    chat_id = update.message.chat.id

    # Verifique privilégios de administrador e contexto de grupo
    se  não verificar (bot, update, override_lock = True ):
        Retorna

    # Bloqueie o bot para este bate-papo
    db.set ( str (chat_id) +  ' _quiet ' , True )

    send_async (bot, chat_id = chat_id, text = ' Got it! ' )


Def  Desconquiável ( bot , atualização ):
    "" " Desconhece o bate-papo " ""

    chat_id = update.message.chat.id

    # Verifique privilégios de administrador e contexto de grupo
    se  não verificar (bot, update, override_lock = True ):
        Retorna

    # Bloqueie o bot para este bate-papo
    db.set ( str (chat_id) +  ' _quiet ' , False )

    send_async (bot, chat_id = chat_id, text = ' Got it! ' )


def  desbloquear ( bot , atualização ):
    "" " Desbloqueia o bate-papo, para que todos possam mudar as configurações " ""

    chat_id = update.message.chat.id

    # Verifique privilégios de administrador e contexto de grupo
    se  não verificar (bot, atualização):
        Retorna

    # Desbloqueie o bot para este bate-papo
    db.set ( str (chat_id) +  ' _lck ' , False )

    send_async (bot, chat_id = chat_id, text = ' Got it! ' )


def  empty_message ( bot , atualização ):
    "" "
    As mensagens vazias podem ser mensagens de status, então verificamos se há uma nova
    membro do grupo, alguém deixou o bate-papo ou se o bot foi adicionado em algum lugar.
    "" "

    # Keep chatlist
    chats = db.get ( ' chats ' )

    se update.message.chat.id não  em bate-papos:
        chats.append (update.message.chat.id)
        db.set ( ' chats ' , chats)
        logger.info ( " Eu fui adicionado a % d chats "  %  len (chats))

    se update.message.new_chat_member não for  Nenhum : 
        # Bot foi adicionado a um bate-papo de grupo
        se update.message.new_chat_member.username ==  BOTNAME :
            retorno apresentar (bot, atualização)
        # Outro usuário se juntou ao bate-papo
        senão :
            Retornar bem-vindo (bot, atualização)

    # Alguém deixou o bate-papo
    elif update.message.left_chat_member não é  Nenhum : 
        se update.message.left_chat_member.username ! =  BOTNAME :
            regresse adeus (bot, atualização)



 erro de def ( bot , atualização , erro , ** kwargs ):
    "" " Gerenciamento de erros " ""

    tente :
        se  isinstance (erro, TelegramError) \
                e error.message ==  " Não autorizado " \
                ou  " PEER_ID_INVALID "  em error.message \
                e  isinstance (atualização, Atualização):

            chats = db.get ( ' chats ' )
            chats.remove (update.message.chat_id)
            db.set ( ' chats ' , chats)
            logger.info ( ' Removido chat_id % s da lista de bate-papo '
                        % update.message.chat_id)
        senão :
            logger.error ( " Ocorreu um erro ( % s ): % s "
                         % ( tipo (erro), erro.message))
    exceto :
        passar


botan =  None
se  BOTAN_TOKEN  ! =  ' BOTANTOKEN ' :
    botan = Botan ( BOTAN_TOKEN )

@run_async
 estatísticas de defeito ( bot , atualização , ** kwargs ):
    se  não botan:
        Retorna

    se botan.track (update.message):
        logger.debug ( " Tracking with botan.io successful " )
    senão :
        logger.info ( "O rastreamento com o botan.io falhou " )


def  main ():
    # Crie o Updater e passe o token do seu bot.
    updater = Updater ( TOKEN , workers = 10 )

    # Obter o despachante para registrar manipuladores
    dp = updater.dispatcher

    dp.add_handler (CommandHandler ( " start " , help ))
    dp.add_handler (CommandHandler ( " ajuda " , ajuda ))
    dp.add_handler (CommandHandler ( ' bem-vindo ' , set_welcome, pass_args = True ))
    dp.add_handler (CommandHandler ( ' adeus ' , set_goodbye, pass_args = True ))
    dp.add_handler (CommandHandler ( ' disable_goodbye ' , disable_goodbye))
    dp.add_handler (CommandHandler ( " bloqueio " , bloqueio))
    dp.add_handler (CommandHandler ( " desbloqueio " , desbloqueio))
    dp.add_handler (CommandHandler ( " silencioso " , silencioso))
    dp.add_handler (CommandHandler ( " inquieto " , inquieto))

    dp.add_handler (MessageHandler ([Filters.status_update], empty_message))
    dp.add_handler (MessageHandler ([Filters.text], estatísticas))

    dp.add_error_handler (erro)

    update_queue = updater.start_polling ( timeout = 30 , clean = False )

    updater.idle ()

se  __name__  ==  ' __main__ ' :
    a Principal()