package fr.customplugin.flygod.managers;

import fr.customplugin.flygod.FlyGodPlugin;
import org.bukkit.OfflinePlayer;
import org.bukkit.configuration.file.FileConfiguration;
import org.bukkit.configuration.file.YamlConfiguration;
import org.bukkit.entity.Player;
import org.bukkit.permissions.PermissionAttachment;

import java.io.File;
import java.io.IOException;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;
import java.util.UUID;
import java.util.logging.Level;

/**
 * Gere l'attribution persistante des permissions flygod.fly et flygod.god.
 * Les permissions Bukkit accordees via un PermissionAttachment ne survivent pas
 * a un redemarrage du serveur : on les stocke donc dans permissions.yml et on
 * les reapplique a chaque connexion du joueur.
 */
public class PermissionManager {

    private final FlyGodPlugin plugin;
    private final File file;
    private FileConfiguration config;

    // Attachments actuellement actifs pour les joueurs connectes
    private final Map<UUID, PermissionAttachment> activeAttachments = new HashMap<>();

    public PermissionManager(FlyGodPlugin plugin) {
        this.plugin = plugin;
        this.file = new File(plugin.getDataFolder(), "permissions.yml");
        load();
    }

    private void load() {
        if (!file.exists()) {
            plugin.getDataFolder().mkdirs();
            try {
                file.createNewFile();
            } catch (IOException e) {
                plugin.getLogger().log(Level.SEVERE, "Impossible de creer permissions.yml", e);
            }
        }
        config = YamlConfiguration.loadConfiguration(file);
    }

    private void save() {
        try {
            config.save(file);
        } catch (IOException e) {
            plugin.getLogger().log(Level.SEVERE, "Impossible de sauvegarder permissions.yml", e);
        }
    }

    private Set<String> getStoredPermissions(UUID uuid) {
        return new HashSet<>(config.getStringList(uuid.toString()));
    }

    /**
     * Accorde une permission (flygod.fly ou flygod.god) a un joueur, de facon persistante.
     */
    public void grant(OfflinePlayer target, String permissionNode) {
        UUID uuid = target.getUniqueId();
        Set<String> perms = getStoredPermissions(uuid);
        perms.add(permissionNode);
        config.set(uuid.toString(), new java.util.ArrayList<>(perms));
        save();

        if (target.isOnline()) {
            applyToPlayer((Player) target);
        }
    }

    /**
     * Retire une permission a un joueur, de facon persistante.
     */
    public void revoke(OfflinePlayer target, String permissionNode) {
        UUID uuid = target.getUniqueId();
        Set<String> perms = getStoredPermissions(uuid);
        perms.remove(permissionNode);
        config.set(uuid.toString(), new java.util.ArrayList<>(perms));
        save();

        if (target.isOnline()) {
            applyToPlayer((Player) target);
        }
    }

    /**
     * (Re)applique toutes les permissions stockees pour un joueur connecte.
     * A appeler a la connexion du joueur.
     */
    public void applyToPlayer(Player player) {
        UUID uuid = player.getUniqueId();

        // On retire un eventuel ancien attachment avant d'en recreer un
        PermissionAttachment old = activeAttachments.remove(uuid);
        if (old != null) {
            player.removeAttachment(old);
        }

        Set<String> perms = getStoredPermissions(uuid);
        if (perms.isEmpty()) {
            return;
        }

        PermissionAttachment attachment = player.addAttachment(plugin);
        for (String perm : perms) {
            attachment.setPermission(perm, true);
        }
        activeAttachments.put(uuid, attachment);
    }

    /**
     * Nettoie l'attachment en memoire quand un joueur se deconnecte.
     */
    public void clearOnQuit(Player player) {
        UUID uuid = player.getUniqueId();
        PermissionAttachment attachment = activeAttachments.remove(uuid);
        if (attachment != null) {
            player.removeAttachment(attachment);
        }
    }
}
